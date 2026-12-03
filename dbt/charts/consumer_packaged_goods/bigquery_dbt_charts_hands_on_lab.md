# dbt Charts add-on: Consumer Packaged Goods — BigQuery

*December 2026. This worksheet starts where your marts worksheet ends: your stockout review marts are
built and tested in your BigQuery dbt dataset. You build an interactive board over them with
[dbt Charts](https://docs.dbtcharts.com) on your workstation.*

## Objective

Turn your **stockout review** marts into an interactive board: headline numbers, flagged and unflagged observations by product category, a what-if review threshold, the distribution of stockout rate and the review summary table. The board lives in your dbt project as one YAML file, next to the models it reads.

**Business question:** Stockout review. Records are order/product observations, not distinct products. The mean is unweighted.

## Requirements

- You finished the [Consumer Packaged Goods marts worksheet](../../wizard/cli/consumer_packaged_goods/bigquery_wizard_cli_hands_on_lab.md) (or another edition that builds the same
  marts on your workstation): `fct_consumer_packaged_goods_observations` and `mart_consumer_packaged_goods_review_summary` are built in your BigQuery dbt dataset, and your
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
   dct query default "select group_name, observation_count, review_count, review_share from {{ ref('mart_consumer_packaged_goods_review_summary') }} order by observation_count desc limit 10"
   ```

   The result prints as CSV.

   > **BigQuery names:** `ref()` writes the full table name for you. If you ever type one by hand,
   > use `dataset.table`: dbt Charts' SQL check misreads the hyphens in a backticked
   > `` `project-id.dataset.table` `` and prints `WARN-PARSE-ERROR`, although the query still runs.

3. The board in Part 4 expects these columns. Your marts worksheet named them, but the dbt Wizard can
   word a column differently:

   | Model | Columns the board reads |
   |---|---|
   | `mart_consumer_packaged_goods_review_summary` | group_name, observation_count, measured_count, missing_metric_count, review_count, mean_metric_value, review_share |
   | `fct_consumer_packaged_goods_observations` | observation_id, group_key, group_name, metric_value, synced_at, requires_review |

   You don't need to check them one by one: in Part 4, `dct validate --warehouse` names any column the
   board reads that your model doesn't produce, and lists the columns it does have. Use your own names in
   the board where they differ.

> **Checkpoint:** `dct query` returns rows from `mart_consumer_packaged_goods_review_summary`.

## Part 4: Build the board

1. Create the board file. Run this, then paste the whole board below, press **Enter**, and press
   **CTRL + D**:

   ```bash
   cat > charts/consumer_packaged_goods_review.yml
   ```

   ```yaml
   title: Stockout Review
   text: |
     Stockout rate from `cpg_records`, by product category. An observation is flagged for
     review when its value is at or above the review threshold. Records are order/product observations, not distinct products. The mean is unweighted.
   variables:
     segment:
       label: Product category
       options:
         query: segments
         column: group_name
     threshold:
       label: Review threshold
       default: 0.1
   queries:
     segments:
       sql: select group_name from {{ ref('mart_consumer_packaged_goods_review_summary') }} order by 1
     totals:
       sql: |
         select
           sum(observation_count) as observations,
           sum(review_count) as flagged,
           sum(review_count) * 1.0 / nullif(sum(measured_count), 0) as review_share
         from {{ ref('mart_consumer_packaged_goods_review_summary') }}
       formats:
         review_share: percent
     by_group:
       sql: |
         select group_name, review_count as flagged, measured_count - review_count as not_flagged
         from {{ ref('mart_consumer_packaged_goods_review_summary') }}
         order by review_count desc
         limit 15
     what_if:
       sql: |
         select group_name,
           sum(case when metric_value >= {{ threshold }} then 1 else 0 end) as flagged_at_threshold
         from {{ ref('fct_consumer_packaged_goods_observations') }}
         where {{ filter('group_name', segment) }}
         group by group_name
         order by flagged_at_threshold desc
         limit 15
     distribution:
       sql: |
         select metric_value
         from {{ ref('fct_consumer_packaged_goods_observations') }}
         where metric_value is not null and {{ filter('group_name', segment) }}
     summary:
       sql: |
         select group_name, observation_count, measured_count, missing_metric_count,
           review_count, mean_metric_value, review_share
         from {{ ref('mart_consumer_packaged_goods_review_summary') }}
         order by observation_count desc
       formats:
         review_share: percent
   charts:
     kpi_observations:
       type: kpi
       query: totals
       value: observations
       label: Observations
     kpi_flagged:
       type: kpi
       query: totals
       value: flagged
       label: Flagged for review
     kpi_share:
       type: kpi
       query: totals
       value: review_share
       label: Share of measured observations flagged
     flagged_by_group:
       type: bar
       title: Flagged and Not Flagged by Product Category
       query: by_group
       x: group_name
       y: [flagged, not_flagged]
       x_label: Product category
     threshold_what_if:
       type: bar
       title: Flagged at the Chosen Threshold
       query: what_if
       x_label: Product category
     value_distribution:
       type: histogram
       title: Stockout Rate Distribution
       query: distribution
       x_label: Stockout rate
     summary_table:
       type: table
       title: Review Summary
       query: summary
   rows:
     - cols: [kpi_observations, kpi_flagged, kpi_share]
     - cols: [flagged_by_group, threshold_what_if]
     - value_distribution
     - summary_table
   ```

   Or open the file in VS Code with `code charts/consumer_packaged_goods_review.yml`, paste it there and save.

2. Check the board against the dbt models and against BigQuery:

   ```bash
   dct validate --warehouse charts/consumer_packaged_goods_review.yml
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
   firefox http://localhost:8080/consumer_packaged_goods_review/ &
   ```

   `dct serve` checks every board in `charts/`, prints each one's URL with `ok` (or its errors), and
   returns. Leave it running: the board re-renders when you save the YAML, so a browser reload shows
   each change.

4. Read through the YAML while the board is open. Each chart has a named query; the chart only says
   which columns go where.

   | YAML | What it does |
   |---|---|
   | `variables` | Two inputs at the top of the board. **Product category** is a dropdown filled by the `segments` query; **Review threshold** starts at `0.1`, the same value as `review_threshold` in your project. |
   | `totals` + three `kpi` charts | Headline numbers from the review summary mart. `formats:` shows the review share as a percentage. |
   | `by_group` + `flagged_by_group` | A bar chart with two series (`y: [flagged, not_flagged]`) per product category, read from the mart. |
   | `what_if` + `threshold_what_if` | Re-applies the review rule (`metric_value >= threshold`) to the fact at the threshold you choose, filtered by the product category you pick. `{{ threshold }}` and `filter('group_name', segment)` are how SQL reads the inputs. |
   | `distribution` + `value_distribution` | A histogram of stockout rate; dbt Charts picks the bins. |
   | `summary` + `summary_table` | The whole review summary mart as a table. |
   | `rows` / `cols` | The layout: rows stack top to bottom, `cols` put charts side by side. |

> **Checkpoint:** `http://localhost:8080/consumer_packaged_goods_review/` shows the board with your data.

## Part 5: Read the board

Answer these from the board, not the SQL. Write the answers down for the wrap-up.

1. Which product category has the most flagged observations, and is it also the one with the highest review share?
2. Set **Review threshold** to the temporary value from the controlled change in your marts worksheet. Do the bars of **Flagged at the Chosen Threshold** add up to the changed flag count you recorded there? (The chart shows at most 15 product category values. The headline numbers and the summary table read the mart, which still uses `0.1`; only the what-if chart moves.)
3. Pick one product category in the dropdown. Which charts change, and why don't the others?
4. How many observations are missing a value (the summary table's missing metric count)? Where would they show up on the histogram?

## Part 6: Add a chart yourself

Add a bar chart of the **mean value by product category** from the review summary mart, titled `Mean Value by Product Category`, and place it under the histogram.

You need a new query under `queries:` (two columns: the group and the measure), a new chart under `charts:` (`type: bar`, `query:` naming your query) and the chart's name in `rows:`. Save the file, run `dct validate --warehouse charts/consumer_packaged_goods_review.yml`, and reload the board.
Compare with the [answer](#full-answer) when you're done.

## Part 7: Save an image and push the board

1. Render the board to a PNG, for a slide or a message:

   ```bash
   dct render charts/consumer_packaged_goods_review.yml --format png --output ~/Desktop/consumer_packaged_goods_review.png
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
   git commit -m "Add the stockout review dbt Charts board"
   git push
   ```

   `git status` should show only `dbt_charts.yml`, `charts/`, `.gitignore` and, if `dct init` added them,
   `.claude/` and `.agents/` (commit those too if you want the skill in your repository). No key file is in
   the project.

> **Checkpoint:** your branch has `charts/consumer_packaged_goods_review.yml`, and `~/Desktop/consumer_packaged_goods_review.png` shows the board.

## Optional: Ask Claude Code to extend the board

If your workstation has Claude Code (`claude --version` prints a version), it can write boards with
the dbt Charts skill `dct init` installed.

1. From `~/lab-dbt`, start it with `claude` and ask, for example:

   ```text
   Read the dct skill. In charts/consumer_packaged_goods_review.yml, add one chart that answers a question the
   board doesn't answer yet, from fct_consumer_packaged_goods_observations or mart_consumer_packaged_goods_review_summary. Validate with
   dct validate --warehouse and fix every error. Don't change the other charts, run dbt or commit.
   ```

2. Review the change with `git diff charts/consumer_packaged_goods_review.yml` and reload the board. Keep it, or restore the file
   with `git checkout -- charts/consumer_packaged_goods_review.yml`.

## What you did

You connected dbt Charts to the dbt project and BigQuery target you already use, explored your marts
from the terminal, built an interactive board with inputs over them, checked it against the models and
the warehouse, extended it yourself, and pushed it to your repository next to the models it reads.

## References

- [dbt Charts documentation](https://docs.dbtcharts.com)
- [Getting started with dbt Charts](https://docs.dbtcharts.com/guides/getting-started)
- [Queries and dbt models](https://docs.dbtcharts.com/queries)
- [Consumer Packaged Goods marts worksheet](../../wizard/cli/consumer_packaged_goods/bigquery_wizard_cli_hands_on_lab.md)
- [Snowflake edition of this worksheet](snowflake_dbt_charts_hands_on_lab.md)

## Full answer

The board with the Part 6 chart added. Different SQL can be right if it shows the same thing.

```yaml
title: Stockout Review
text: |
  Stockout rate from `cpg_records`, by product category. An observation is flagged for
  review when its value is at or above the review threshold. Records are order/product observations, not distinct products. The mean is unweighted.
variables:
  segment:
    label: Product category
    options:
      query: segments
      column: group_name
  threshold:
    label: Review threshold
    default: 0.1
queries:
  segments:
    sql: select group_name from {{ ref('mart_consumer_packaged_goods_review_summary') }} order by 1
  totals:
    sql: |
      select
        sum(observation_count) as observations,
        sum(review_count) as flagged,
        sum(review_count) * 1.0 / nullif(sum(measured_count), 0) as review_share
      from {{ ref('mart_consumer_packaged_goods_review_summary') }}
    formats:
      review_share: percent
  by_group:
    sql: |
      select group_name, review_count as flagged, measured_count - review_count as not_flagged
      from {{ ref('mart_consumer_packaged_goods_review_summary') }}
      order by review_count desc
      limit 15
  what_if:
    sql: |
      select group_name,
        sum(case when metric_value >= {{ threshold }} then 1 else 0 end) as flagged_at_threshold
      from {{ ref('fct_consumer_packaged_goods_observations') }}
      where {{ filter('group_name', segment) }}
      group by group_name
      order by flagged_at_threshold desc
      limit 15
  distribution:
    sql: |
      select metric_value
      from {{ ref('fct_consumer_packaged_goods_observations') }}
      where metric_value is not null and {{ filter('group_name', segment) }}
  summary:
    sql: |
      select group_name, observation_count, measured_count, missing_metric_count,
        review_count, mean_metric_value, review_share
      from {{ ref('mart_consumer_packaged_goods_review_summary') }}
      order by observation_count desc
    formats:
      review_share: percent
  mean_by_group:
    sql: |
      select group_name, mean_metric_value
      from {{ ref('mart_consumer_packaged_goods_review_summary') }}
      where mean_metric_value is not null
      order by mean_metric_value desc
      limit 15
charts:
  kpi_observations:
    type: kpi
    query: totals
    value: observations
    label: Observations
  kpi_flagged:
    type: kpi
    query: totals
    value: flagged
    label: Flagged for review
  kpi_share:
    type: kpi
    query: totals
    value: review_share
    label: Share of measured observations flagged
  flagged_by_group:
    type: bar
    title: Flagged and Not Flagged by Product Category
    query: by_group
    x: group_name
    y: [flagged, not_flagged]
    x_label: Product category
  threshold_what_if:
    type: bar
    title: Flagged at the Chosen Threshold
    query: what_if
    x_label: Product category
  value_distribution:
    type: histogram
    title: Stockout Rate Distribution
    query: distribution
    x_label: Stockout rate
  summary_table:
    type: table
    title: Review Summary
    query: summary
  mean_by_group:
    type: bar
    title: Mean Value by Product Category
    query: mean_by_group
    x_label: Product category
rows:
  - cols: [kpi_observations, kpi_flagged, kpi_share]
  - cols: [flagged_by_group, threshold_what_if]
  - value_distribution
  - mean_by_group
  - summary_table
```
