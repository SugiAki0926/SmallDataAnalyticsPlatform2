# selector　による効率的なモデル選択

## 目的

`selector`を利用して、モデルを効率よく行うための方法を学習する。

- [selector](https://docs.getdbt.com/reference/node-selection/methods?version=2#selector)
‐ [YAML Selectors](https://docs.getdbt.com/reference/node-selection/yaml-selectors?version=2)

`selector`とは、dbtのモデル選択を効率化するための機能で、`selector`を使用することで、特定の条件に基づいてモデルを選択し、実行することができる。
これにより、プロジェクト内のモデルを柔軟に管理し、必要な部分だけを実行することが可能になる。

## 現状の整理

`selector`の学習時点では、このようなモデル構成になっている。

```mermaid
flowchart TB
  subgraph sources [source ec]
    direction TB
    srcOrders[ec.orders]
    srcProducts[ec.products]
    srcCustomers[ec.customers]
    srcCategories[ec.categories]
    srcCatalog[ec.product_catalog]
  end

  subgraph staging [staging]
    direction TB
    stgOrders[stg_ec__orders]
    stgProducts[stg_ec__products]
    stgCustomers[stg_ec__customers]
    stgCategories[stg_ec__categories]
    stgCatalog[stg_ec__product_catalog]
  end

  factOrders[fact_orders]
  seedGroups[category_reporting_groups]
  snapCatalog[snap_product_catalog]

  subgraph marts [mart]
    direction TB
    martDaily[mart_daily_sales]
    martProduct[mart_product_sales]
    martCustomer[mart_customer_sales]
    martGroup[mart_sales_by_reporting_group]
    martPrice[mart_order_price_comparison]
  end

  exposureReport[ec_sales_learning_report]

  srcOrders --> stgOrders
  srcProducts --> stgProducts
  srcCustomers --> stgCustomers
  srcCategories --> stgCategories
  srcCatalog --> stgCatalog
  srcCatalog --> snapCatalog

  stgOrders --> factOrders
  stgProducts --> factOrders
  stgCustomers --> factOrders
  stgCategories --> factOrders

  factOrders --> martDaily
  factOrders --> martProduct
  factOrders --> martCustomer
  factOrders --> martGroup
  factOrders --> martPrice

  stgProducts --> martProduct
  stgCategories --> martProduct
  stgCustomers --> martCustomer
  seedGroups --> martGroup
  snapCatalog --> martPrice

  martDaily --> exposureReport
  martProduct --> exposureReport
  martCustomer --> exposureReport
  martGroup --> exposureReport
```

16個のモデルが存在する。上記の図では`lab`は含んでいない。以後、説明のためにコマンドのログの不要な部分は記載しない。また、ログの出力を加工して、見やすくしている。


```bash
# dbt ls --target dev --resource-type model --select package:dap2
01:02:41  Running with dbt=1.12.6
01:02:43  Registered adapter: postgres=1.11.0
01:02:51  [WARNING]: Configuration paths exist in your dbt_project.yml file which do not apply to any resources.
There are 1 unused configuration paths:
- models.dap2.dim
01:02:54  Found 16 models, 1 snapshot, 24 data tests, 1 seed, 5 sources, 1 exposure, 986 macros, 2 unit tests
dap2.fact.fact_orders
dap2.lab.lab_order_amount
dap2.lab.lab_order_batch
dap2.lab.lab_orders_append
dap2.lab.lab_orders_delete_insert
dap2.lab.lab_orders_merge
dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group
dap2.staging.ec.stg_ec__categories
dap2.staging.ec.stg_ec__customers
dap2.staging.ec.stg_ec__orders
dap2.staging.ec.stg_ec__product_catalog
dap2.staging.ec.stg_ec__products
```

`selector`を使わないと、`run, build, test`時には、16個のモデルがすべて実行される。更新に必要のないモデルが含まれている場合、無駄な時間とコストがかかることになる。
`selector`を使うことで、必要なモデルだけを実行することができる。`seed、snapshot、exposure、test` も同じ文法で選べる。

## selectorについて
### 基本的な使い方

`--select` はモデル名で部分集合を作る。スペースを開けた場合は和集合、`--exclude` はその集合から引く集合除算と考えるとわかりやすい。また、`+`をつけると、親子関係のモデルも含めることができる。

`+fact_orders`は、fact_ordersの親モデルである`stg_ec__orders`, `stg_ec__products`, `stg_ec__customers`, `stg_ec__categories`も含めることができる。つまり、`+` は辺をたどることができる。`@` は下流をビルドするために必要な上流まで含むして方法。

```bash
# dbt ls --target dev --select +fact_orders --resource-type model
dap2.fact.fact_orders

dap2.staging.ec.stg_ec__categories
dap2.staging.ec.stg_ec__customers
dap2.staging.ec.stg_ec__orders
dap2.staging.ec.stg_ec__products
```

`+fact_orders+`は、fact_ordersの子モデルも含めることができる。

```bash
# dbt ls --target dev --select +fact_orders+ --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group

dap2.staging.ec.stg_ec__categories
dap2.staging.ec.stg_ec__customers
dap2.staging.ec.stg_ec__orders
dap2.staging.ec.stg_ec__products
```

数字を追加することで、`2+model+1`のように段数も指定できる。`1+mart_daily_sales` は `mart_daily_sales` と `fact_orders` です。staging は2段上なので、ここには出ない。


```bash
# dbt ls --target dev --select "+mart_daily_sales" --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_daily_sales

dap2.staging.ec.stg_ec__categories
dap2.staging.ec.stg_ec__customers
dap2.staging.ec.stg_ec__orders
dap2.staging.ec.stg_ec__products

# dbt ls --target dev --select "1+mart_daily_sales" --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_daily_sales
```

`@fact_orders` は、`fact_orders+` のモデルに上流を足す。`fact_orders` 自身の上流である4つの staging が入り、下流 mart だけが参照している親が入る。`+fact_orders+` だけでは、seed の `category_reporting_groups` と、snapshot の `snap_product_catalog` は選択されない。


```bash
# dbt ls --target dev --select "@fact_orders" --resource-type model --resource-type seed --resource-type snapshot
dap2.fact.fact_orders

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group

dap2.staging.ec.stg_ec__categories
dap2.staging.ec.stg_ec__customers
dap2.staging.ec.stg_ec__orders
dap2.staging.ec.stg_ec__products

dap2.category_reporting_groups
dap2.snap_product_catalog.snap_product_catalog
```

###　方法名を使ったモデル選択

方法名を使ったモデル選択と書くとわかりにくいが、`path, fqn, config, source, package`などの方法を使って、モデルを選択することができる。


```bash
# dbt ls --target dev --select "path:models/mart" --resource-type model

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group
```

configを使うことで、lab系のモデルには、`config.materialized:incremental`を指定しているので、incrementalモデルだけを選択することができる。

```bash
# dbt ls --target dev --select "config.materialized:incremental" --resource-type model

dap2.fact.fact_orders
dap2.lab.lab_orders_append
dap2.lab.lab_orders_delete_insert
dap2.lab.lab_orders_merge
```

方法は組み込み合わせることもできる。ただ、下記の通り方法をカンマでつなげば、`AND`条件で選択される。スペースでつなげると、`OR`条件で選択される。


```bash
# dbt ls --target dev --select "path:models/lab,config.materialized:incremental" --resource-type model

dap2.lab.lab_orders_append
dap2.lab.lab_orders_delete_insert
dap2.lab.lab_orders_merge


# dbt ls --target dev --select "path:models/lab config.materialized:incremental" --resource-type model

dap2.fact.fact_orders

dap2.lab.lab_order_amount
dap2.lab.lab_order_batch
dap2.lab.lab_orders_append
dap2.lab.lab_orders_delete_insert
dap2.lab.lab_orders_merge
```

`source:ec.orders+`は、sourceのec.ordersを参照しているモデルを選択することができる。`+`をつけることで、親子関係のモデルも含めることができる。

```bash
# dbt ls --target dev --select "source:ec.orders+" --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group

dap2.staging.ec.stg_ec__orders
```

`--exclude`は、この方法名を用いたモデル選択の方法と組み合わせると便利。モデルとして、`path:models/mart`を選択し、`mart_order_price_comparison`は除外、という使い方ができる。


```bash
# dbt ls --target dev --select "path:models/mart" --exclude mart_order_price_comparison --resource-type model
dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group
```

他にも下記のように、複数の`path`と`config`を組み合わせることもできる。

```bash
dbt ls --target dev --select "(path:models/lab path:models/fact),config.materialized:incremental" --resource-type model
```


### `tags`を使ったモデル選択

`tags`を使ったモデル選択では、`dbt_project.yml`やモデルのymlファイルに`tags`を指定することで、特定のタグがついているモデルを選択することができる。まずは現状の確認を行う。martのモデルは5つ存在している。

```bash
# dbt ls --target dev --select "path:models/mart" --resource-type model

-- dbt_project.ymlにtagsを記載
dap2.mart.mart_product_sales
dap2.mart.mart_customer_sales
dap2.mart.mart_sales_by_reporting_group
-- mart_daily_sales.ymlにtagsを記載
dap2.mart.mart_daily_sales
-- 何もしない
dap2.mart.mart_order_price_comparison
```

学習のため、`transform/dap2/dbt_project.yml` の `mart:`に `+tags: ["reporting"]` を次の3モデルに足し、`mart_daily_sales` と `mart_order_price_comparison` は、意図的に書かないでおく。また、`mart_daily_sales` には直接的に、`mart_daily_sales.yml` の `config` に `tags` を足す。

```bash
-- transform/dap2/dbt_project.yml
    mart:
      +schema: mart
      +materialized: table
      +dbt-osmosis: "{model}.yml"
      mart_product_sales:
        +tags: ["reporting"]
      mart_customer_sales:
        +tags: ["reporting"]
      mart_sales_by_reporting_group:
        +tags: ["reporting"]
    lab:
      +tags: ["experiment"]

‐‐ transform/dap2/models/mart/mart_daily_sales.yml
    config:
      tags: ["reporting"]
      contract:
        enforced: true
```

`tags`を使ったモデル選択は、`--select "tag:experiment"`のように指定することで、`experiment`タグがついているモデルを選択することができる。ここで注目したいのが、`lab`のモデルは、直接モデルのymlファイルには`tags`の指定をしていない。`dbt_project.yml`に記載されているので、`tag:experiment`で選択することができる。

```bash
# dbt ls --target dev --select "tag:experiment" --resource-type model
dap2.lab.lab_order_amount
dap2.lab.lab_order_batch
dap2.lab.lab_orders_append
dap2.lab.lab_orders_delete_insert
dap2.lab.lab_orders_merge
```

`"tag:reporting"`の場合、`dbt_project.yml`で指定した3モデルと、`mart_daily_sales.yml`で直接指定した1モデルの合計4モデルが選択される。`mart_order_price_comparison`は、`dbt_project.yml`にも`mart_daily_sales.yml`にも指定されていないので、選択されない。

```bash
# dbt ls --target dev --select "tag:reporting" --resource-type model
dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group
```


### `selectors.yml`を使った方法

`selectors.yml`を使うことで、複雑なモデル選択を簡単に行うことができる。`selectors.yml`は、dbtプロジェクトのルートディレクトリに配置されるYAMLファイルで、複数の選択条件を定義することができる。呼び方は2つあり、`dbt ls --selector <selector_name>` と `dbt ls --select "selector:<selector_name>" `。

まずは下記のファイルを作成する。`mart_and_fact`は、fact と mart。lab は除外する。`models_without_lab`は、models 配下から lab を除外する。

```bash
-- transform/dap2/selectors.yml
selectors:
  - name: mart_and_fact
    description: fact と mart。lab は除外。
    definition:
      union:
        - method: path
          value: models/fact
        - method: path
          value: models/mart
        - exclude:
            - method: path
              value: models/lab
  - name: models_without_lab
    description: models 配下から lab を除外。
    definition:
      union:
        - method: path
          value: models
        - exclude:
            - method: path
              value: models/lab

```

呼び方は異なるが、結果は同じである。`--selector`の方が、`--select "selector:<selector_name>"`よりも短く書けるので便利。

```bash
# dbt ls --target dev --selector mart_and_fact --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group

# dbt ls --target dev --select "selector:mart_and_fact" --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group
```

`default: true`をつけると、`--selector`や`--select "selector:<selector_name>"`を指定しなくても、デフォルトで選択される。

```bash
  - name: mart_and_fact
    description: fact と mart。lab は和に含まれない。
    default: true
    definition: ////

# dbt ls --target dev --resource-type model
dap2.fact.fact_orders

dap2.mart.mart_customer_sales
dap2.mart.mart_daily_sales
dap2.mart.mart_order_price_comparison
dap2.mart.mart_product_sales
dap2.mart.mart_sales_by_reporting_group
```

### `state`との関わり

`state:` は、 `tag` や `path` と同じ `--select` の方法のひとつで、比べる相手は、保存してある `manifest.json` 。変更の検出手順、dev での差分ビルド、prod への反映は、ここでは記載しない。[About_SlimCI.md](About_SlimCI.md) の「STEP 3：変更モデルだけを確認する」以降を参照。

`state:modified` は、比較用 manifest から変わったノードと、新しいノードを選択する。`state:modified+` は、そこに下流を足す。

- `state:modified.body` は SQL 本文
- `state:modified.configs` は設定。`database`、`schema`、`alias`、`tags`、`meta` は除く
- `state:modified.relation` は database、schema、alias
- `state:modified.macros` は使っているマクロ
- `state:modified.contract` は契約
- `state:modified.persisted_descriptions` は、`persist_docs` が有効な説明
- `state:new` は、比較用 manifest に無いノード
- `state:old` は、比較用 manifest にもあるノード
- `state:unmodified` は、あるが変わっていないノード
