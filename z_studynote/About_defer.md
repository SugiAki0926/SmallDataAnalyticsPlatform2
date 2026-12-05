# deferとは

## 目的

ここでは、dbtのslimCIで使用されるdeferについての理解を深める。

## 実験環境を構築する

`fact_orders` を参照する `mart_daily_sales` を題材に、同じ SQL を環境ごとに別の場所へ書けるようにする。

下の図は `fact_orders` を中心にした簡略図。たとえば `mart_product_sales` が商品・カテゴリの staging を直接参照する依存は省略している。コマンドはローカル学習用 DB に接続した状態で、`transform/dap2` から実行する。

```mermaid
flowchart LR
    stgCategories["stg_ec__categories (view)"]
    stgCustomers["stg_ec__customers (view)"]
    stgOrders["stg_ec__orders (view)"]
    stgProducts["stg_ec__products (view)"]

    factOrders["fact_orders (incremental)"]

    martDaily["mart_daily_sales (table)"]
    martCustomer["mart_customer_sales (table)"]
    martProduct["mart_product_sales (table)"]
    martGroup["mart_sales_by_reporting_group (table)"]
    martPrice["mart_order_price_comparison (table)"]

    exposureReport["ec_sales_learning_report (exposure)"]

    stgCategories --> factOrders
    stgCustomers --> factOrders
    stgOrders --> factOrders
    stgProducts --> factOrders

    factOrders --> martDaily
    factOrders --> martCustomer
    factOrders --> martProduct
    factOrders --> martGroup
    factOrders --> martPrice

    martDaily --> exposureReport
    martCustomer --> exposureReport
    martProduct --> exposureReport
    martGroup --> exposureReport
```

```bash
# ローカル学習用の DB に接続していることを確認してから進む
DEFER_DIR=$(mktemp -d "${TMPDIR:-/tmp}/dbt-defer-study.XXXXXXXX")
mkdir -p "$DEFER_DIR"/{before,after}
# echo $DEFER_DIR
# /tmp/dbt-defer-study.kutXV34k

study_dbt() {
  dbt "$@" \
    --profiles-dir ./profile \
    --target-path "$DEFER_DIR/out" \
    --log-path "$DEFER_DIR/logs"
}

study_psql() {
  PGPASSWORD="$POSTGRES_PASSWORD" psql -X -v ON_ERROR_STOP=1 \
    -h "$POSTGRES_HOST" -p "$POSTGRES_PORT" \
    -U "$POSTGRES_USER" -d "$POSTGRES_DB" "$@"
}

# baseline は SQL を編集する前に取る
dbt debug --target prod --profiles-dir ./profile --log-path "$DEFER_DIR/logs" &&
  study_dbt run --target prod --select '+mart_daily_sales' &&
  cp "$DEFER_DIR/out/manifest.json" "$DEFER_DIR/before/manifest.json"

1 of 6 OK created sql view model prod_staging.stg_ec__categories ............... [CREATE VIEW in 0.06s]
2 of 6 OK created sql view model prod_staging.stg_ec__customers ................ [CREATE VIEW in 0.14s]
3 of 6 OK created sql view model prod_staging.stg_ec__orders ................... [CREATE VIEW in 0.02s]
4 of 6 OK created sql view model prod_staging.stg_ec__products ................. [CREATE VIEW in 0.03s]
5 of 6 OK created sql incremental model prod_fact.fact_orders .................. [INSERT 0 1800 in 0.09s]
6 of 6 OK created sql table model prod_mart.mart_daily_sales ................... [INSERT 0 14 in 0.06s]
```

後続の dbt コマンドが `out/manifest.json` を上書きすることがあるので、`before/manifest.json` を比較基準として固定する。manifest には定義、依存関係、relation 名が記録されるが、その relation が DB に実在することや、どんな行が入っているかは保証しない。

```bash
python3 - "$DEFER_DIR/before/manifest.json" <<'PY'
import json
import sys

with open(sys.argv[1]) as f:
    nodes = json.load(f)["nodes"]
for name in ("fact_orders", "mart_daily_sales"):
    node = nodes[f"model.dap2.{name}"]
    print(node["unique_id"], node["relation_name"], node["depends_on"]["nodes"])
PY

# 出力結果は上からunique_id、relation_name、depends_on.nodes

model.dap2.fact_orders
"dap2_warehouse"."prod_fact"."fact_orders" #<-relation
[
  'model.dap2.stg_ec__orders',
  'model.dap2.stg_ec__products',
  'model.dap2.stg_ec__customers',
  'model.dap2.stg_ec__categories'
]

model.dap2.mart_daily_sales
"dap2_warehouse"."prod_mart"."mart_daily_sales"  #<-relation
['model.dap2.fact_orders']
```

## `--defer`とは

dbtの`--defer`は、 `ref()` の参照先を変える役割がある。言葉だけではわかりにくいので、ここでは上流を選択しないまま、`mart_daily_sales` が `fact_orders` をどこから読むのかを見てみる。

`compile` で SQL を観察して、参照先が変わる条件を整理する。`defer` は、選択集合に上流を足したり、`relation` をコピーしたりする機能ではない。

```bash
show_mart_ref() {
  awk 'tolower($1) == "from" {print NR ": " $0; found = 1} END {exit !found}' \
    "$DEFER_DIR/out/compiled/dap2/models/mart/mart_daily_sales.sql"
}

# dev_fact.fact_ordersの存在確認
study_psql -c "select to_regclass('dev_fact.fact_orders') as dev_fact_orders;"

   dev_fact_orders
----------------------
 dev_fact.fact_orders
(1 row)

# A：defer なし
study_dbt compile --target dev --select mart_daily_sales && show_mart_ref
-- 7: from "dap2_warehouse"."dev_fact"."fact_orders"

# B：通常の defer
study_dbt compile --target dev --select mart_daily_sales \
  --defer --state "$DEFER_DIR/before" && show_mart_ref

7: from "dap2_warehouse"."dev_fact"."fact_orders"

# C：defer で、未選択の上流は state 側を優先
study_dbt compile --target dev --select mart_daily_sales \
  --defer --favor-state --state "$DEFER_DIR/before" && show_mart_ref

7: from "dap2_warehouse"."prod_fact"."fact_orders"
```

以下は最初の確認で `dev_fact.fact_orders` が存在した場合の出力。この relation がなければ、B も本番を参照する。

| ケース | 指定したオプション | `FROM` の参照先 | 理由 |
|---|---|---|---|
| A：defer なし | なし | `dev_fact.fact_orders` | 現在のターゲット `dev` を参照する |
| B：通常の defer | `--defer --state "$DEFER_DIR/before"` | `dev_fact.fact_orders` | 未選択の上流でも、`dev` に存在すればそちらを使う |
| C：state 側を優先 | `--defer --favor-state --state "$DEFER_DIR/before"` | `prod_fact.fact_orders` | 未選択の上流は、`dev` に存在していても manifest に記録された参照先を優先する |

dbt が決めているのは、`mart_daily_sales.sql` の `from {{ ref("fact_orders") }}` をどのテーブル名に置き換えるか。

実験前、`dev_fact.fact_orders` がすでに存在している。一方、`before/manifest.json` の `relation_name` には `fact_orders` の本番側の名前として `prod_fact.fact_orders` が記録されている。A〜C では、この dev/prod のどちらを参照するかを比べた。

- A：`defer` なし。
  - `--target dev` なので、`FROM dev_fact.fact_orders`。
- B：`--defer --state`
  - 未選択の上流について、まず `relation` の `dev_fact.fact_orders` があるか確認。
  - 今回はあるので、A と同じ `FROM dev_fact.fact_orders` を利用。
    - なかった場合、`manifest` に記録された `prod_fact.fact_orders` を使う。
- C：`--defer --favor-state --state`。
  - 未選択の上流である`fact_orders` は `relation` として、`dev` にテーブルがあるが、`manifest` 側を優先して `FROM prod_fact.fact_orders` 。
  - たとえば、同じ日付の注文が dev に100件、prod に120件あるとする。`run` した場合、A と B は `dev` の100件、C は `prod` の120件を対象にする。

つまり、**B は「未選択の上流が dev になければ prod」、C は「未選択の上流が、dev にあっても manifest(artifact)優先」**。

`-- target dev` とあっても `--defer` がつくことで、`relation`の参照先の判断を遅らせ、切り替えることができる、という具合。

## `state:modified` と `state:modified+` の違いは何か

ここは別の `selector` のノートでまとめたので、さらっとおさらい。`fact_orders.sql` のみ一時的に編集するので、編集直前のファイルを退避。

```bash
# 変更がないかを確認
study_dbt ls --target dev --state "$DEFER_DIR/before" \
  --select 'state:modified,package:dap2' --resource-type model --output name

03:55:01  [WARNING]: The selection criterion 'state:modified,package:dap2' does not match any enabled nodes
03:55:01  [WARNING]: No nodes selected!

cp -n models/fact/fact_orders.sql "$DEFER_DIR/fact_orders.original.sql"
```

`fact_orders.sql`を下記の通り書き換える。変更ができれば良いので、意味はない。

```diff
- orders.quantity,
+ orders.quantity * 1 as quantity,
```

前者(`state:modified` )は `fact_orders`、後者(`state:modified+`)はそれに `mart_daily_sales` など下流の mart を足した結果となる。

```bash
for selector in 'state:modified' 'state:modified+'; do
  study_dbt ls --target dev --state "$DEFER_DIR/before" --select "$selector,package:dap2" --resource-type model --output name
done

03:57:46  Running with dbt=1.12.6
[省略]
fact_orders
~~~~~~
03:57:50  Running with dbt=1.12.6
[省略]
fact_orders
mart_customer_sales
mart_daily_sales
mart_order_price_comparison
mart_product_sales
mart_sales_by_reporting_group
```

もとに戻す。

```bash
cp "$DEFER_DIR/fact_orders.original.sql" models/fact/fact_orders.sql
study_dbt ls --target dev --state "$DEFER_DIR/before" \
  --select 'state:modified,package:dap2' --resource-type model --output name

04:17:34  [WARNING]: The selection criterion 'state:modified,package:dap2' does not match any enabled nodes
04:17:34  [WARNING]: No nodes selected!
```

## SlimCI(Dev環境をPRの検証先に見立てた学習用)

PR 専用スキーマは作らず、`dev` を PR の検証先に見立てて Slim CI を試す。`state:modified+` は実行範囲、`--defer` は未選択の上流の参照解決、`--target` は作成先。

今回の PR で変えるのは、`mart_daily_sales` の平均注文額を丸める処理。その変更を確認するために、注文データの整形から `fact_orders` の作成までやり直す必要はない。既存の `prod_fact.fact_orders` を読み、変更した `mart_daily_sales` だけを検証先に作れば、上流の再ビルドを待たずに、本番相当のデータで変更を試せる。

たとえば、自分の開発スキーマには、昨日作った `fact_orders` が残っているとする。今日 `mart_daily_sales` を実行すれば、その `fact_orders` を使って動作を確認できる。一方、PRを受け取ったCIは、そのPRのために用意したスキーマで、同じ変更を自動で検証する。自分の手元で「動いた」と確認するのが開発で、チームが「このPRのコードでビルドとテストが通った」と確認できるようにするのがCI。なので、CIで本番環境のデータを使うことで、本番前にCIで検証してから、マージして本番へ反映する。このような場面で、本番の上流データに対して、変更した集計が動くかを確認したい場合に役立つ。

`mart_daily_sales.sql` を一時的に編集するので、編集直前のファイルを退避。

```bash
cp -n models/mart/mart_daily_sales.sql "$DEFER_DIR/mart_daily_sales.original.sql"
```

`mart_daily_sales.sql`の変更ができれば良いので、意味はない。

```diff
- avg(order_amount) as avg_order_amount
+ round(avg(order_amount), 2) as avg_order_amount
```

本番の注文データを借りて、変更した集計を dev に作り、既存の売上合計テストを実行する。

```bash
study_dbt ls    --target dev --select 'state:modified+' --indirect-selection eager --state "$DEFER_DIR/before" --output name &&
study_dbt build --target dev --select 'state:modified+' --indirect-selection eager --defer --favor-state --state "$DEFER_DIR/before" &&
show_mart_ref
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
04:24:16  Running with dbt=1.12.6
04:24:16  Registered adapter: postgres=1.11.0
04:24:17  [WARNING]: Configuration paths exist in your dbt_project.yml file which do not apply to any resources.
There are 1 unused configuration paths:
- models.dap2.dim
04:24:17  Found 16 models, 1 snapshot, 24 data tests, 1 seed, 5 sources, 1 exposure, 986 macros, 2 unit tests
ec_sales_learning_report
mart_daily_sales
assert_mart_daily_sales_amount
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
04:24:21  Running with dbt=1.12.6
04:24:21  Registered adapter: postgres=1.11.0
04:24:21  [WARNING]: Configuration paths exist in your dbt_project.yml file which do not apply to any resources.
There are 1 unused configuration paths:
- models.dap2.dim
04:24:22  Found 16 models, 1 snapshot, 24 data tests, 1 seed, 5 sources, 1 exposure, 986 macros, 2 unit tests
04:24:22
04:24:22  Concurrency: 1 threads (target='dev')
04:24:22
04:24:22  1 of 3 START sql table model dev_mart.mart_daily_sales ......................... [RUN]
04:24:22  1 of 3 OK created sql table model dev_mart.mart_daily_sales .................... [INSERT 0 14 in 0.16s]
04:24:22  2 of 3 NO-OP exposure ec_sales_learning_report ................................. [NO-OP in 0.00s]
04:24:22  3 of 3 START test assert_mart_daily_sales_amount ............................... [RUN]
04:24:22  3 of 3 PASS assert_mart_daily_sales_amount ..................................... [PASS in 0.03s]
04:24:22
04:24:22  Finished running 1 exposure, 1 table model, 1 test in 0 hours 0 minutes and 0.55 seconds (0.55s).
04:24:22
04:24:22  Completed successfully
04:24:22
04:24:22  Done. PASS=2 WARN=0 ERROR=0 SKIP=0 NO-OP=1 REUSED=0 TOTAL=3

8: from "dap2_warehouse"."prod_fact"."fact_orders"
```

本番の集計テーブルは書き換えてない。ログでは、次の2行を見比べると分かる。

- `OK created sql table model dev_mart.mart_daily_sales`
- `from "dap2_warehouse"."prod_fact"."fact_orders"`
- 何を作ったか：
  - `state:modified+` で選ばれた `mart_daily_sales` 。
  - `fact_orders` は変更しておらず、今回のビルド対象ではない。
- どこに書いたか：
  - 上のログの `dev_mart.mart_daily_sales`。`--target dev` が書き込み先を決める。
- どこから読んだか：
  - FROM の `prod_fact.fact_orders`。`--defer --favor-state` により、未選択の `fact_orders` の読取先が `prod` になる。

[assert_mart_daily_sales_amount.sql](../transform/dap2/tests/assert_mart_daily_sales_amount.sql) の `PASS` が示すのは、dev の日別売上合計を足した値が、参照した本番 `fact_orders` の売上合計と一致したこと。変更した `avg_order_amount` の丸めそのものは、このテストでは検証していない。

このようなケースのように、上流のモデルを作り直すには時間がかかるけれど、今回の変更は下流だけという PR で役立つ。これが dbt の Slim CI の使いどころとのこと。

それでは、`main` マージ後の本番反映を再現しておく。`mart_daily_sales.sql` をそのまま使い、`before/manifest.json` は固定したまま、`after/` に今回の成果物を保存。本番環境には`prod_fact.fact_orders`があるので`defer` は必要ない。

- `main` に入ったコードを本番役で解釈したときの差分を確認
- 成功した `build` の成果物だけを保存。失敗したらここで止める
- 同じ成功ビルドの2ファイルを `after/` にセットで残す

```bash
study_dbt ls \
  --target prod \
  --select 'state:modified+' \
  --indirect-selection eager \
  --state "$DEFER_DIR/before" \
  --output name &&
study_dbt build \
  --target prod \
  --select 'state:modified+' \
  --indirect-selection eager \
  --state "$DEFER_DIR/before" &&
cp "$DEFER_DIR/out/manifest.json" "$DEFER_DIR/out/run_results.json" "$DEFER_DIR/after/"

05:25:53  Running with dbt=1.12.6
05:25:53  Registered adapter: postgres=1.11.0
05:25:54  Unable to do partial parsing because config vars, config profile, or config target have changed
05:25:54  Unable to do partial parsing because profile has changed
05:25:56  Found 16 models, 1 snapshot, 24 data tests, 1 seed, 5 sources, 1 exposure, 986 macros, 2 unit tests
ec_sales_learning_report
mart_daily_sales
assert_mart_daily_sales_amount

```

## 上流を選択した場合の `--favor-state` の動き

例えば、下記のようなコマンドを実行したとする。

```bash
study_dbt compile --target dev --select mart_daily_sales fact_orders --defer --favor-state --state "$DEFER_DIR/after" && show_mart_ref

8: from "dap2_warehouse"."dev_fact"."fact_orders"
```

`after/manifest.json` が `prod` の最新の状態なので「prod から読む」と思うと間違える。`--favor-state` が `prod` を優先するのは、今回の `--select` に入っていない上流だけなので、`fact_orders`が今回は入っているので、`dev`から読まれる。つまり、``--defer --favor-state --state` **は「未選択の上流を借りるなら、どの** `manifest` **を使うか」を指定するか、である。**今回 `dev` で作ると選んだモデルまで、`prod` に切り替える指定ではない。

## `dbt clone`?

`defer` は `ref()` の参照先を変えるだけだが、`clone` は DB に `relation` を作る。ここでは `dev` を同期先に見立て、さきほど作った `dev_mart.mart_daily_sales` を置き換える。目で見て分かる通り、下記のような変更を加える。

```bash
study_psql <<'SQL'
update dev_mart.mart_daily_sales as d
set avg_order_amount = -999
where d.order_date = (
    select min(d2.order_date)
    from dev_mart.mart_daily_sales as d2
    join prod_mart.mart_daily_sales as p using (order_date)
)
and (
    select relkind from pg_class
    where oid = 'dev_mart.mart_daily_sales'::regclass
) = 'r'
returning order_date, avg_order_amount;
SQL
 order_date | avg_order_amount
------------+------------------
 2026-11-06 |             -999
(1 row)

study_psql <<'SQL'
select d.order_date,
       d.avg_order_amount as dev_avg,
       p.avg_order_amount as prod_avg
from dev_mart.mart_daily_sales as d
join prod_mart.mart_daily_sales as p using (order_date)
order by d.order_date
limit 1;
SQL
 order_date | dev_avg | prod_avg
------------+---------+----------
 2026-11-06 |    -999 |    63.49
(1 row)
```

Postgres の `clone` では、`dev_mart.mart_daily_sales` が `prod_mart.mart_daily_sales` を読むビューになる。`--full-refresh` は既存の同期先を置き換える指定。

```bash
study_dbt clone \
  --target dev \
  --state "$DEFER_DIR/after" \
  --select mart_daily_sales \
  --full-refresh
06:22:08  Running with dbt=1.12.6
06:22:08  Registered adapter: postgres=1.11.0
06:22:09  [WARNING]: Configuration paths exist in your dbt_project.yml file which do not apply to any resources.
There are 1 unused configuration paths:
models.dap2.dim
06:22:09  Found 16 models, 1 snapshot, 24 data tests, 1 seed, 5 sources, 1 exposure, 986 macros, 2 unit tests
06:22:09
06:22:09  Concurrency: 1 threads (target='dev')
06:22:09
06:22:09  Completed successfully
06:22:09
06:22:09  Done. PASS=1 WARN=0 ERROR=0 SKIP=0 NO-OP=0 REUSED=0 TOTAL=1
```

`clone` が完了したので`dev_mart.mart_daily_sales`の from は　`FROM prod_mart.mart_daily_sales`になっていることがわかる。ちなみに、`prod_mart.mart_daily_sales` を読むビューで `dev` 側を置き換える。prod 側のテーブルはそのままではあるが、`dev`側のテーブルは削除され、ビューになる。

```bash
study_psql <<'SQL'
select schemaname, viewname, definition
from pg_views
where schemaname = 'dev_mart' and viewname = 'mart_daily_sales';
SQL
 schemaname |     viewname     |             definition
------------+------------------+-------------------------------------
 dev_mart   | mart_daily_sales |  SELECT order_date,                +
            |                  |     cnt_orders,                    +
            |                  |     sum_quantity,                  +
            |                  |     sum_order_amount,              +
            |                  |     avg_order_amount               +
            |                  |    FROM prod_mart.mart_daily_sales;
(1 row)
```

`-999` が見えなくなったのは、dev の行を修正したからではない。dev のテーブルが本番を参照するビューに置き換わり、dev 側から本番の値が見えるようになった。データをコピーしたわけではない。

```bash
study_psql <<'SQL'
select d.order_date,
       d.avg_order_amount as dev_avg,
       p.avg_order_amount as prod_avg
from dev_mart.mart_daily_sales as d
join prod_mart.mart_daily_sales as p using (order_date)
order by d.order_date
limit 1;
SQL
 order_date | dev_avg | prod_avg
------------+---------+----------
 2026-11-06 |   63.49 |    63.49
(1 row)
```

## まとめ：GitHub Actions で PR 検証（CI）から本番反映（CD）まで

ここでは、注文マート `mart_a` に会員ランクを追加する 架空の PR を例に、同じ変更が GitHub Actions で CI と CD でどう処理されるかをまとめる。
あくまでも学習用なので、実務で使用できるものでもない。

GitHub Actions では、`main` 向け PR の作成・更新（`pull_request`）で CI が、マージ後の `main` への `push` で CD が起動する想定。
以下は流れを理解するための例で、モデル名は架空、`ci` は PR ごとに異なるスキーマに書き込む仮のターゲット。実際のワークフローや接続設定は作らない。

### 1. PR で何を変えるか

本番の `mart_a` は注文データの `fct_a` だけを参照している状態。今回の PR では会員ランクを扱う `stg_b`・`dim_b` を追加し、`mart_a` が `fct_a` と `dim_b` を顧客 ID で `LEFT JOIN` するように変更する。

- `stg_a`：注文の元データを整える。変更なし。すでに本番環境に存在している。
- `fct_a`：`stg_a` から注文データを作る。変更なし。すでに本番環境に存在している。
- `stg_b`：会員ランクの元データを整える。新規。
- `dim_b`：`stg_b` から顧客ごとの会員ランクを作る。新規。
- `mart_a`：`fct_a` と `dim_b` を結合する。今回 JOIN を追加。

`mart_a` の直接の上流は `fct_a` と `dim_b`。`stg_a` と `stg_b` はそれぞれのさらに上流にある。

### 2. CI：PR の変更を PR 専用スキーマで実行する

CI はオブジェクトストレージなどに保存される直近に成功した本番デプロイの `manifest.json` を `./state/prod-before/` に取得し、PR のコードで次を実行する。ディレクトリ名などは例である。

```bash
dbt run \
  --target ci \
  --state ./state/prod-before \
  --select 'state:modified+' \
  --defer \
  --target-path ./target-ci
```

1. `--state` **で比較元を指定。** PR のモデル定義を、保存済みの本番 manifest と比較。
2. `state:modified+` **で実行対象を選択。**
   1. 新規の `stg_b`・`dim_b` と変更された `mart_a` は、`state:modified` の時点で選ばれる。
   2. 末尾の `+` で下流に選択を広げる。たとえば `mart_a` を参照する `mart_b` があれば対象になる。
3. `--defer` **で未選択の参照先を決める。**
   1. `fct_a` **は未選択である。PR 専用スキーマに** `fct_a` **がなければ、manifest に記録された本番の** `fct_a` **を読む。**
   2. 再実行などで CI 側に `fct_a` があれば、このコマンドではそちらを優先する。
4. `--target ci` **に依存順で作る。**
   1. `stg_b`、`dim_b` の順で CI に作る。
   2. CI 側に `fct_a` がない場合、`defer`のとおり本番の `fct_a` と CI の `dim_b` を JOIN して、CI に `mart_a` を作る。

ここで示す `dbt run` はモデルの実行までで、dbt テストも検証するなら `dbt test` を別途実行するか、`dbt build` を使う。

### 3. CD：マージ後のコードを本番に反映する

CD は CI の成果物や比較結果をそのまま使わず、**CD 開始時点で直近に成功した本番 manifest** を `./state/prod-before/` に取得し直す。マージ後の `main` のコードで次を実行する。

```bash
dbt run \
  --target prod \
  --state ./state/prod-before \
  --select 'state:modified+' \
  --target-path ./target-prod
```

1. `--state` **で比較元を指定。** マージ後の `main` のモデル定義を、直近に成功した本番 manifest と比較する。CI が manifest A を使っていても、その後に別の本番反映が成功して manifest B が保存されていれば、CD は B を使う。
2. `state:modified+` **で実行対象を選択。** 比較元に今回の変更がまだ含まれていなければ、新規の `stg_b`・`dim_b` と変更された `mart_a` が選ばれる。末尾の `+` で下流にも広がる。
3. `--target prod` では、通常の `ref()` がすでに本番にある `fct_a` を参照できるため、この構成では `--defer` は不要。

### 4. CD の成功後：次回の比較元を更新する

- **実行前**：直前に成功した本番の `manifest.json` を `./state/prod-before/` に取得する。
- **実行中**：取得した manifest と `main` のコードを比較し、今回の manifest は `./target-prod/` に出力する。
- **成功後**：`./target-prod/manifest.json` をオブジェクトストレージに保存し、次回の CI・CD の比較元にする。失敗時は今回の manifest を成功基準として公開しない。

`--state` の入力先と `--target-path` の出力先を分けることで、今回の dbt 実行が比較元の manifest を上書きするのを防ぐ。
