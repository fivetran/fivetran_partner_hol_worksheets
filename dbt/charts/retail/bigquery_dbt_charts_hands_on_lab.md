# dbt Charts add-on: Retail — BigQuery

*December 2026. This worksheet starts where your marts worksheet ends: your retail inventory priorities marts are
built and tested in your BigQuery dbt dataset. You build an interactive board over them with
[dbt Charts](https://docs.dbtcharts.com) on your workstation.*

## Objective

Turn your **retail inventory priorities** marts into an interactive board: headline replenishment numbers, replenishment status by category, the weekly sales trend and the product/store pairs to replenish first, all filtered by region. The board lives in your dbt project as one YAML file, next to the models it reads.

**Business question:** Retail inventory priorities. The latest observation per product/store is historical inventory, not a demand forecast.

## Requirements

- You finished the [Retail marts worksheet](../../wizard/cli/retail/bigquery_wizard_cli_hands_on_lab.md) (or another edition that builds the same
  marts on your workstation): `fct_retail_inventory_weekly` and `mart_retail_inventory_priorities` are built in your BigQuery dbt dataset, and your
  branch is pushed.
- The same Linux workstation, with your project cloned at `~/lab-dbt`, the key file `~/.dbt/bigquery_key.json` in place and
  `dbtf debug` passing. dbt Charts (`dct`) is pre-installed.
- Credentials stay in the files under `~/.dbt/`. Boards hold SQL and YAML only, never a key, password or token.

## Part 1: Open your project and check dbt Charts

1. Open the **Gateway URL** from your 1Password link, sign in with your **Guacamole Username** and
   **Guacamole Password**, and click the **Terminal** icon on the bottom menu.

   > **Tips:** In the workstation terminal, paste with **CTRL + SHIFT + V**. Guacamole's clipboard
   > can occasionally paste empty or the previous item you copied — if that happens, press
   > **CTRL + ALT + SHIFT** to open the Guacamole clipboard panel, paste the text into its box, close
   > the panel and paste again in the terminal. If the browser session disconnects, click **Reconnect**
   > (your terminal and files stay intact).

2. Go to your project and check the tool:

   ```bash
   cd ~/lab-dbt
   dct --version
   ```

   You should see `dct 0.13.0`. dbt Charts runs in its own environment, apart from `dbtf` and `dbt`.

3. dbt Charts finds your models through the dbt manifest (`target/manifest.json`). Refresh it, so it
   matches the models you built:

   ```bash
   dbtf parse
   ```

4. Run the dbt Charts health check, including a test query against BigQuery:

   ```bash
   dct doctor --with-warehouse
   ```

   Every line should be ✓ and the summary `0 failed, 0 warnings`: `project` finds `~/lab-dbt`,
   `profiles` finds `~/.dbt/profiles.yml`, `adapter` reports `bigquery` and `connection` reports
   `connected`. dbt Charts uses the same profile and key file as dbt; it needs no credentials of its own.

   If `connection` fails, check that `~/.dbt/bigquery_key.json` still exists (re-create it from the **BigQuery Service Account JSON**
   field in your 1Password link, as in your marts worksheet) and that `dbtf debug` passes.

> **Checkpoint:** `dct doctor --with-warehouse` reports 0 failed.

## Part 2: Add dbt Charts to your project

1. Set up the project for boards:

   ```bash
   dct init
   ```

   It creates `dbt_charts.yml` (project settings), a `charts/` folder with `charts/meta.yml` (defaults
   for every board), and adds dbt Charts' output folder to `.gitignore`. It also installs a dbt Charts
   skill for AI assistants under `.claude/` and `.agents/` (used in the optional part at the end). It
   never overwrites a file that already exists.

2. Leave `dbt_charts.yml` as it is. With no `sources:` in it, board SQL runs on the connection your dbt
   profile already uses.

3. See what changed:

   ```bash
   git status
   ```

> **Checkpoint:** `charts/` and `dbt_charts.yml` exist in `~/lab-dbt`.

## Part 3: Explore your marts from the terminal

1. List the sources dbt Charts can query:

   ```bash
   dct query
   ```

   It prints one source, named after your dbt profile (`default`). Boards and `dct query` use it.

2. Query your mart. `{{ ref('...') }}` works here as it does in dbt: dbt Charts resolves it from the
   manifest to the table in your BigQuery dbt dataset.

   ```bash
   dct query default "select region, count(*) as pairs, sum(case when needs_replenishment then 1 else 0 end) as to_replenish from {{ ref('mart_retail_inventory_priorities') }} group by region order by pairs desc"
   ```

   The result prints as CSV.

   > **BigQuery names:** `ref()` writes the full table name for you. If you ever type one by hand,
   > use `dataset.table`: dbt Charts' SQL check misreads the hyphens in a backticked
   > `` `project-id.dataset.table` `` and prints `WARN-PARSE-ERROR`, although the query still runs.

3. The board in Part 4 expects these columns. Your marts worksheet named them, but the dbt Wizard can
   word a column differently:

   | Model | Columns the board reads |
   |---|---|
   | `mart_retail_inventory_priorities` | product_store_key, row_id, product_id, product_name, category, store_id, store_name, region, inventory_date, is_anomaly, current_stock_level, weekly_sales_volume, days_of_supply, restock_lead_time_days, needs_replenishment, synced_at |
   | `fct_retail_inventory_weekly` | row_id, product_id, store_id, product_name, category, store_name, region, inventory_date, is_anomaly, current_stock_level, weekly_sales_volume, days_of_supply, restock_lead_time_days, synced_at |

   You don't need to check them one by one: in Part 4, `dct validate --warehouse` names any column the
   board reads that your model doesn't produce, and lists the columns it does have. Use your own names in
   the board where they differ.

> **Checkpoint:** `dct query` returns rows from `mart_retail_inventory_priorities`.

## Part 4: Build the board

1. Create the board file. Run this, then paste the whole board below, press **Enter**, and press
   **CTRL + D**:

   ```bash
   cat > charts/retail_inventory.yml
   ```

   ```yaml
   title: Retail Inventory Priorities
   text: |
     The latest inventory observation for each product and store, from `inv_weekly_data`.
     A pair needs replenishment when its days of supply are below its restock lead time.
     This is historical inventory, not a demand forecast.
   variables:
     region:
       options:
         query: regions
         column: region
   queries:
     regions:
       sql: select distinct region from {{ ref('mart_retail_inventory_priorities') }} where region is not null order by 1
     totals:
       sql: |
         select
           count(*) as product_store_pairs,
           sum(case when needs_replenishment then 1 else 0 end) as needs_replenishment,
           sum(case when needs_replenishment then 1 else 0 end) * 1.0 / nullif(count(*), 0) as replenishment_share
         from {{ ref('mart_retail_inventory_priorities') }}
         where {{ filter('region', region) }}
       formats:
         replenishment_share: percent
     by_category:
       sql: |
         select coalesce(category, 'Unknown') as category,
           sum(case when needs_replenishment then 1 else 0 end) as needs_replenishment,
           sum(case when needs_replenishment then 0 else 1 end) as covered
         from {{ ref('mart_retail_inventory_priorities') }}
         where {{ filter('region', region) }}
         group by 1
         order by needs_replenishment desc
     weekly_sales:
       sql: |
         select inventory_date, sum(weekly_sales_volume) as weekly_sales_volume
         from {{ ref('fct_retail_inventory_weekly') }}
         where inventory_date is not null and {{ filter('region', region) }}
         group by inventory_date
         order by inventory_date
     priorities:
       sql: |
         select product_name, store_name, region, category, days_of_supply,
           restock_lead_time_days, current_stock_level, inventory_date
         from {{ ref('mart_retail_inventory_priorities') }}
         where needs_replenishment and {{ filter('region', region) }}
         order by days_of_supply - restock_lead_time_days, product_name
         limit 25
   charts:
     kpi_pairs:
       type: kpi
       query: totals
       value: product_store_pairs
       label: Product/store pairs
     kpi_needs:
       type: kpi
       query: totals
       value: needs_replenishment
       label: Need replenishment
     kpi_share:
       type: kpi
       query: totals
       value: replenishment_share
       label: Share needing replenishment
     category_status:
       type: bar
       title: Replenishment Status by Category
       query: by_category
       x: category
       y: [needs_replenishment, covered]
     sales_trend:
       type: line
       title: Weekly Sales Volume
       query: weekly_sales
     priority_table:
       type: table
       title: Pairs to Replenish First
       query: priorities
   rows:
     - cols: [kpi_pairs, kpi_needs, kpi_share]
     - cols: [category_status, sales_trend]
     - priority_table
   ```

   Or open the file in VS Code with `code charts/retail_inventory.yml`, paste it there and save.

2. Check the board against the dbt models and against BigQuery:

   ```bash
   dct validate --warehouse charts/retail_inventory.yml
   ```

   - An `error` means the board can't render; it names the query, the line and the fix. A
     column-name error (`ERR-DBT-MODEL-COLUMN-MISSING`) lists the columns your model really has: use
     one of them in the board and validate again.
   - `WARN-DBT-QUERY-COLUMNS-INDETERMINATE` on the queries that read a board input (`{{ ... }}` in the
     SQL) is expected: dbt Charts can't check those column names until the board runs, so it says so.
     Any other warning names the edit that fixes it.

3. Start the board server in the background and open the board in Firefox:

   ```bash
   dct serve --detach --port 8080
   firefox http://localhost:8080/retail_inventory/ &
   ```

   `dct serve` checks every board in `charts/`, prints each one's URL with `ok` (or its errors), and
   returns. Leave it running: the board re-renders when you save the YAML, so a browser reload shows
   each change.

4. Read through the YAML while the board is open. Each chart has a named query; the chart only says
   which columns go where.

   | YAML | What it does |
   |---|---|
   | `variables` | One input, **Region**, a dropdown filled by the `regions` query. Every chart reads it through `filter('region', region)`. |
   | `totals` + three `kpi` charts | Headline numbers from the priorities mart (one row per product/store). `formats:` shows the share as a percentage. |
   | `by_category` + `category_status` | A bar chart with two series per category: pairs that need replenishment and pairs that are covered. |
   | `weekly_sales` + `sales_trend` | A line chart from the weekly fact: total sales volume per inventory date. |
   | `priorities` + `priority_table` | The pairs that need replenishment, the ones furthest below their lead time first. |
   | `rows` / `cols` | The layout: rows stack top to bottom, `cols` put charts side by side. |

> **Checkpoint:** `http://localhost:8080/retail_inventory/` shows the board with your data.

## Part 5: Read the board

Answer these from the board, not the SQL. Write the answers down for the wrap-up.

1. Which category has the most product/store pairs that need replenishment?
2. Pick a region. Do its pairs to replenish come from one store or from several?
3. Does the weekly sales trend explain the replenishment list? Remember the mart keeps only the latest week per pair.
4. Change `review_threshold` (extra lead-time days) in `dbt_project.yml`, rebuild with `dbtf build --select +mart_retail_inventory_priorities` and reload the board. Then set it back and rebuild again.

## Part 6: Add a chart yourself

Add a bar chart of the **average days of supply by region** from the priorities mart, titled `Average Days of Supply by Region`, and place it under the sales trend row.

You need a new query under `queries:` (two columns: the region and the measure), a new chart under `charts:` (`type: bar`, `query:` naming your query) and the chart's name in `rows:`. Save the file, run `dct validate --warehouse charts/retail_inventory.yml`, and reload the board.
Compare with the [answer](#full-answer) when you're done.

## Part 7: Save an image and push the board

1. Render the board to a PNG, for a slide or a message:

   ```bash
   dct render charts/retail_inventory.yml --format png --output ~/Desktop/retail_inventory.png
   ```

   `dct render` exits with an error if any chart fails, so a PNG means every chart rendered.

2. Stop the board server:

   ```bash
   dct serve --stop --port 8080
   ```

3. Commit and push the board with the dbt Charts project files, on the branch you pushed in your marts
   worksheet:

   ```bash
   git status
   git add dbt_charts.yml charts/ .gitignore
   git commit -m "Add the retail inventory priorities dbt Charts board"
   git push
   ```

   `git status` should show only `dbt_charts.yml`, `charts/`, `.gitignore` and, if `dct init` added them,
   `.claude/` and `.agents/` (commit those too if you want the skill in your repository). No key file is in
   the project.

> **Checkpoint:** your branch has `charts/retail_inventory.yml`, and `~/Desktop/retail_inventory.png` shows the board.

## Optional: Ask Claude Code to extend the board

If your workstation has Claude Code (`claude --version` prints a version), it can write boards with
the dbt Charts skill `dct init` installed.

1. From `~/lab-dbt`, start it with `claude` and ask, for example:

   ```text
   Read the dct skill. In charts/retail_inventory.yml, add one chart that answers a question the
   board doesn't answer yet, from fct_retail_inventory_weekly or mart_retail_inventory_priorities. Validate with
   dct validate --warehouse and fix every error. Don't change the other charts, run dbt or commit.
   ```

2. Review the change with `git diff charts/retail_inventory.yml` and reload the board. Keep it, or restore the file
   with `git checkout -- charts/retail_inventory.yml`.

## What you did

You connected dbt Charts to the dbt project and BigQuery target you already use, explored your marts
from the terminal, built an interactive board with inputs over them, checked it against the models and
the warehouse, extended it yourself, and pushed it to your repository next to the models it reads.

## References

- [dbt Charts documentation](https://docs.dbtcharts.com)
- [Getting started with dbt Charts](https://docs.dbtcharts.com/guides/getting-started)
- [Queries and dbt models](https://docs.dbtcharts.com/queries)
- [Retail marts worksheet](../../wizard/cli/retail/bigquery_wizard_cli_hands_on_lab.md)
- [Snowflake edition of this worksheet](snowflake_dbt_charts_hands_on_lab.md)

## Full answer

The board with the Part 6 chart added. Different SQL can be right if it shows the same thing.

```yaml
title: Retail Inventory Priorities
text: |
  The latest inventory observation for each product and store, from `inv_weekly_data`.
  A pair needs replenishment when its days of supply are below its restock lead time.
  This is historical inventory, not a demand forecast.
variables:
  region:
    options:
      query: regions
      column: region
queries:
  regions:
    sql: select distinct region from {{ ref('mart_retail_inventory_priorities') }} where region is not null order by 1
  totals:
    sql: |
      select
        count(*) as product_store_pairs,
        sum(case when needs_replenishment then 1 else 0 end) as needs_replenishment,
        sum(case when needs_replenishment then 1 else 0 end) * 1.0 / nullif(count(*), 0) as replenishment_share
      from {{ ref('mart_retail_inventory_priorities') }}
      where {{ filter('region', region) }}
    formats:
      replenishment_share: percent
  by_category:
    sql: |
      select coalesce(category, 'Unknown') as category,
        sum(case when needs_replenishment then 1 else 0 end) as needs_replenishment,
        sum(case when needs_replenishment then 0 else 1 end) as covered
      from {{ ref('mart_retail_inventory_priorities') }}
      where {{ filter('region', region) }}
      group by 1
      order by needs_replenishment desc
  weekly_sales:
    sql: |
      select inventory_date, sum(weekly_sales_volume) as weekly_sales_volume
      from {{ ref('fct_retail_inventory_weekly') }}
      where inventory_date is not null and {{ filter('region', region) }}
      group by inventory_date
      order by inventory_date
  priorities:
    sql: |
      select product_name, store_name, region, category, days_of_supply,
        restock_lead_time_days, current_stock_level, inventory_date
      from {{ ref('mart_retail_inventory_priorities') }}
      where needs_replenishment and {{ filter('region', region) }}
      order by days_of_supply - restock_lead_time_days, product_name
      limit 25
  supply_by_region:
    sql: |
      select coalesce(region, 'Unknown') as region, avg(days_of_supply) as avg_days_of_supply
      from {{ ref('mart_retail_inventory_priorities') }}
      group by 1
      order by avg_days_of_supply
charts:
  kpi_pairs:
    type: kpi
    query: totals
    value: product_store_pairs
    label: Product/store pairs
  kpi_needs:
    type: kpi
    query: totals
    value: needs_replenishment
    label: Need replenishment
  kpi_share:
    type: kpi
    query: totals
    value: replenishment_share
    label: Share needing replenishment
  category_status:
    type: bar
    title: Replenishment Status by Category
    query: by_category
    x: category
    y: [needs_replenishment, covered]
  sales_trend:
    type: line
    title: Weekly Sales Volume
    query: weekly_sales
  priority_table:
    type: table
    title: Pairs to Replenish First
    query: priorities
  supply_by_region:
    type: bar
    title: Average Days of Supply by Region
    query: supply_by_region
rows:
  - cols: [kpi_pairs, kpi_needs, kpi_share]
  - cols: [category_status, sales_trend]
  - supply_by_region
  - priority_table
```
