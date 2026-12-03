# dbt Charts add-on: NewsAPI — BigQuery

*December 2026. This worksheet starts where your marts worksheet ends: your news source coverage marts are
built and tested in your BigQuery dbt dataset. You build an interactive board over them with
[dbt Charts](https://docs.dbtcharts.com) on your workstation.*

## Objective

Turn your **news source coverage** marts into an interactive board: headline coverage numbers, articles by source, articles per day, the title-length distribution and the coverage table, filtered by category. The board lives in your dbt project as one YAML file, next to the models it reads.

**Business question:** News source coverage. Coverage is limited to the configured API endpoints, filters and synced rows; it is not the complete news universe.

## Requirements

- You finished the [NewsAPI marts worksheet](../../wizard/cli/newsapi/bigquery_wizard_cli_hands_on_lab.md) (or another edition that builds the same
  marts on your workstation): `fct_newsapi_articles` and `mart_newsapi_source_coverage` are built in your BigQuery dbt dataset, and your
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
   dct query default "select example_source_name, article_count, matched_articles from {{ ref('mart_newsapi_source_coverage') }} order by article_count desc limit 10"
   ```

   The result prints as CSV.

   > **BigQuery names:** `ref()` writes the full table name for you. If you ever type one by hand,
   > use `dataset.table`: dbt Charts' SQL check misreads the hyphens in a backticked
   > `` `project-id.dataset.table` `` and prints `WARN-PARSE-ERROR`, although the query still runs.

3. The board in Part 4 expects these columns. Your marts worksheet named them, but the dbt Wizard can
   word a column differently:

   | Model | Columns the board reads |
   |---|---|
   | `mart_newsapi_source_coverage` | source_key, example_source_name, article_count, matched_articles, short_title_count, missing_title_count, first_publication, last_publication |
   | `fct_newsapi_articles` | url, source_id, source_key, source_name, category, language, country, published_at, title, directory_matched, title_length, synced_at, short_title |

   You don't need to check them one by one: in Part 4, `dct validate --warehouse` names any column the
   board reads that your model doesn't produce, and lists the columns it does have. Use your own names in
   the board where they differ.

> **Checkpoint:** `dct query` returns rows from `mart_newsapi_source_coverage`.

## Part 4: Build the board

1. Create the board file. Run this, then paste the whole board below, press **Enter**, and press
   **CTRL + D**:

   ```bash
   cat > charts/newsapi_coverage.yml
   ```

   ```yaml
   title: News Source Coverage
   text: |
     Articles from the NewsAPI endpoints you synced, deduplicated by URL. Coverage is limited to
     the configured endpoints, filters and synced rows; it is not the complete news universe.
   variables:
     category:
       options:
         query: categories
         column: category
   queries:
     categories:
       sql: select distinct category from {{ ref('fct_newsapi_articles') }} where category is not null order by 1
     totals:
       sql: |
         select
           sum(article_count) as articles,
           count(*) as source_keys,
           sum(matched_articles) * 1.0 / nullif(sum(article_count), 0) as matched_share
         from {{ ref('mart_newsapi_source_coverage') }}
       formats:
         matched_share: percent
     top_sources:
       sql: |
         select example_source_name as source, short_title_count as short,
           article_count - short_title_count as longer
         from {{ ref('mart_newsapi_source_coverage') }}
         order by article_count desc
         limit 15
     daily:
       sql: |
         select cast(published_at as date) as published_date, count(*) as articles
         from {{ ref('fct_newsapi_articles') }}
         where published_at is not null
           and {{ filter('category', category) }}
         group by 1
         order by 1
     title_lengths:
       sql: |
         select title_length
         from {{ ref('fct_newsapi_articles') }}
         where title_length is not null
           and {{ filter('category', category) }}
     coverage:
       sql: |
         select example_source_name, article_count, matched_articles, short_title_count,
           missing_title_count, first_publication, last_publication
         from {{ ref('mart_newsapi_source_coverage') }}
         order by article_count desc
   charts:
     kpi_articles:
       type: kpi
       query: totals
       value: articles
       label: Articles
     kpi_sources:
       type: kpi
       query: totals
       value: source_keys
       label: Source keys
     kpi_matched:
       type: kpi
       query: totals
       value: matched_share
       label: Matched to the source directory
     source_bar:
       type: bar
       title: Articles by Source
       query: top_sources
       x: source
       y: [short, longer]
       y_label: Articles
     daily_line:
       type: line
       title: Articles per Day
       query: daily
     title_hist:
       type: histogram
       title: Title Length Distribution
       query: title_lengths
       x_label: Title length (characters)
     coverage_table:
       type: table
       title: Source Coverage
       query: coverage
   rows:
     - cols: [kpi_articles, kpi_sources, kpi_matched]
     - cols: [source_bar, daily_line]
     - title_hist
     - coverage_table
   ```

   Or open the file in VS Code with `code charts/newsapi_coverage.yml`, paste it there and save.

2. Check the board against the dbt models and against BigQuery:

   ```bash
   dct validate --warehouse charts/newsapi_coverage.yml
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
   firefox http://localhost:8080/newsapi_coverage/ &
   ```

   `dct serve` checks every board in `charts/`, prints each one's URL with `ok` (or its errors), and
   returns. Leave it running: the board re-renders when you save the YAML, so a browser reload shows
   each change.

4. Read through the YAML while the board is open. Each chart has a named query; the chart only says
   which columns go where.

   | YAML | What it does |
   |---|---|
   | `variables` | One input, **Category**, a dropdown of the directory categories. The per-day and title-length charts read it through `filter('category', category)`; articles not in the source directory have no category and show only under **All**. |
   | `totals` + three `kpi` charts | Headline numbers from the coverage mart. `formats:` shows the matched share as a percentage. |
   | `top_sources` + `source_bar` | A bar chart with two series per source: short titles and longer titles. |
   | `daily` + `daily_line` | A line chart from the article fact: articles per publication date. |
   | `title_lengths` + `title_hist` | A histogram of title length; dbt Charts picks the bins. |
   | `coverage` + `coverage_table` | The whole coverage mart as a table. |
   | `rows` / `cols` | The layout: rows stack top to bottom, `cols` put charts side by side. |

> **Checkpoint:** `http://localhost:8080/newsapi_coverage/` shows the board with your data.

## Part 5: Read the board

Answer these from the board, not the SQL. Write the answers down for the wrap-up.

1. Which source contributes the most articles, and what share of its titles are short?
2. What share of articles matched the source directory? Where do the unmatched ones appear on the board?
3. Pick a category. Which charts change, and why don't the others?
4. Do the publication dates cover the period you expected from your sync? What would explain gaps?

## Part 6: Add a chart yourself

Add a bar chart of **articles by country** from the article fact, titled `Articles by Country`, and place it under the histogram.

You need a new query under `queries:` (two columns: the country and the count), a new chart under `charts:` (`type: bar`, `query:` naming your query) and the chart's name in `rows:`. Save the file, run `dct validate --warehouse charts/newsapi_coverage.yml`, and reload the board.
Compare with the [answer](#full-answer) when you're done.

## Part 7: Save an image and push the board

1. Render the board to a PNG, for a slide or a message:

   ```bash
   dct render charts/newsapi_coverage.yml --format png --output ~/Desktop/newsapi_coverage.png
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
   git commit -m "Add the news source coverage dbt Charts board"
   git push
   ```

   `git status` should show only `dbt_charts.yml`, `charts/`, `.gitignore` and, if `dct init` added them,
   `.claude/` and `.agents/` (commit those too if you want the skill in your repository). No key file is in
   the project.

> **Checkpoint:** your branch has `charts/newsapi_coverage.yml`, and `~/Desktop/newsapi_coverage.png` shows the board.

## Optional: Ask Claude Code to extend the board

If your workstation has Claude Code (`claude --version` prints a version), it can write boards with
the dbt Charts skill `dct init` installed.

1. From `~/lab-dbt`, start it with `claude` and ask, for example:

   ```text
   Read the dct skill. In charts/newsapi_coverage.yml, add one chart that answers a question the
   board doesn't answer yet, from fct_newsapi_articles or mart_newsapi_source_coverage. Validate with
   dct validate --warehouse and fix every error. Don't change the other charts, run dbt or commit.
   ```

2. Review the change with `git diff charts/newsapi_coverage.yml` and reload the board. Keep it, or restore the file
   with `git checkout -- charts/newsapi_coverage.yml`.

## What you did

You connected dbt Charts to the dbt project and BigQuery target you already use, explored your marts
from the terminal, built an interactive board with inputs over them, checked it against the models and
the warehouse, extended it yourself, and pushed it to your repository next to the models it reads.

## References

- [dbt Charts documentation](https://docs.dbtcharts.com)
- [Getting started with dbt Charts](https://docs.dbtcharts.com/guides/getting-started)
- [Queries and dbt models](https://docs.dbtcharts.com/queries)
- [NewsAPI marts worksheet](../../wizard/cli/newsapi/bigquery_wizard_cli_hands_on_lab.md)
- [Snowflake edition of this worksheet](snowflake_dbt_charts_hands_on_lab.md)

## Full answer

The board with the Part 6 chart added. Different SQL can be right if it shows the same thing.

```yaml
title: News Source Coverage
text: |
  Articles from the NewsAPI endpoints you synced, deduplicated by URL. Coverage is limited to
  the configured endpoints, filters and synced rows; it is not the complete news universe.
variables:
  category:
    options:
      query: categories
      column: category
queries:
  categories:
    sql: select distinct category from {{ ref('fct_newsapi_articles') }} where category is not null order by 1
  totals:
    sql: |
      select
        sum(article_count) as articles,
        count(*) as source_keys,
        sum(matched_articles) * 1.0 / nullif(sum(article_count), 0) as matched_share
      from {{ ref('mart_newsapi_source_coverage') }}
    formats:
      matched_share: percent
  top_sources:
    sql: |
      select example_source_name as source, short_title_count as short,
        article_count - short_title_count as longer
      from {{ ref('mart_newsapi_source_coverage') }}
      order by article_count desc
      limit 15
  daily:
    sql: |
      select cast(published_at as date) as published_date, count(*) as articles
      from {{ ref('fct_newsapi_articles') }}
      where published_at is not null
        and {{ filter('category', category) }}
      group by 1
      order by 1
  title_lengths:
    sql: |
      select title_length
      from {{ ref('fct_newsapi_articles') }}
      where title_length is not null
        and {{ filter('category', category) }}
  coverage:
    sql: |
      select example_source_name, article_count, matched_articles, short_title_count,
        missing_title_count, first_publication, last_publication
      from {{ ref('mart_newsapi_source_coverage') }}
      order by article_count desc
  by_country:
    sql: |
      select coalesce(country, 'Not in directory') as country, count(*) as articles
      from {{ ref('fct_newsapi_articles') }}
      group by 1
      order by articles desc
      limit 15
charts:
  kpi_articles:
    type: kpi
    query: totals
    value: articles
    label: Articles
  kpi_sources:
    type: kpi
    query: totals
    value: source_keys
    label: Source keys
  kpi_matched:
    type: kpi
    query: totals
    value: matched_share
    label: Matched to the source directory
  source_bar:
    type: bar
    title: Articles by Source
    query: top_sources
    x: source
    y: [short, longer]
    y_label: Articles
  daily_line:
    type: line
    title: Articles per Day
    query: daily
  title_hist:
    type: histogram
    title: Title Length Distribution
    query: title_lengths
    x_label: Title length (characters)
  coverage_table:
    type: table
    title: Source Coverage
    query: coverage
  by_country:
    type: bar
    title: Articles by Country
    query: by_country
rows:
  - cols: [kpi_articles, kpi_sources, kpi_matched]
  - cols: [source_bar, daily_line]
  - title_hist
  - by_country
  - coverage_table
```
