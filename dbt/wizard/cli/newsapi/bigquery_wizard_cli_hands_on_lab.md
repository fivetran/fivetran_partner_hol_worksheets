# dbt Wizard CLI add-on: NewsAPI / Connector SDK — BigQuery

*November 2026. This worksheet starts after the source lab's initial sync. You run dbt Fusion
and the dbt Wizard CLI on a provided Linux workstation, against your own copy of the dbt
project, then look at the results in DBeaver.*

## Objective

Build **News source coverage** from the synced NewsAPI / Connector SDK data. Connect dbt on your workstation to your
personal BigQuery target, create two tested marts with the dbt Wizard CLI, test a
controlled change to the business rule, view the results in BigQuery and push your work to
your repository.

## Requirements and instructor preparation

- Complete the source lab and successfully sync `top_headlines` and `sources` (and optionally `everything`) into your own destination. Use **Fivetran → Connection → Schema** to confirm names and selected columns.
- A Linux workstation, accessed in your browser, with dbt Fusion (`dbtf`), Git and the dbt
  Wizard CLI (`wizard`) pre-installed. Wizard is already configured to use the lab's AI
  model; you don't sign in to it or provide a key.
- Your own private copy of `dbt-newsapi-lab`, a GitHub repository named `lab-dbt-...` that only your
  workstation can reach.
- Credentials belong only in the files this worksheet names under `~/.dbt/`, never in SQL,
  YAML, prompts or Git.

## Part 0: Credentials

All of these are in the 1Password link your instructor provided.

### Workstation and dbt project

- **Gateway URL**, **Guacamole Username** and **Guacamole Password** for your workstation.
- **Git Clone Command** for your copy of the dbt project. The command clones it into `~/lab-dbt`.

### BigQuery

- **BigQuery Project ID**, **BigQuery dbt Dataset**, **BigQuery Location** and
  **BigQuery Service Account JSON**, the key dbt and DBeaver use to connect. The key is
  yours for this lab only: keep it on your workstation and never commit it.

## Part 1: Log in to your workstation

1. Open the **Gateway URL** and sign in with your **Guacamole Username** and
   **Guacamole Password**.
2. Click the **Terminal** icon on the bottom menu.

   > **Tips:** In the workstation terminal, paste with **CTRL + SHIFT + V**. Guacamole's
   > clipboard can occasionally paste empty or the previous item you copied — if that
   > happens, press **CTRL + ALT + SHIFT** to open the Guacamole clipboard panel, paste the
   > text into its box, close the panel and paste again in the terminal. If the browser
   > session disconnects, click **Reconnect** (your terminal and files stay intact).

3. Confirm the tools are there:

   ```bash
   dbtf --version
   wizard --version
   git --version
   ```

   - `dbtf` is **dbt Fusion** (dbt v2). Every dbt command in this worksheet uses `dbtf`. Plain
     `dbt` on this workstation is dbt Core 1.x; don't mix the two in one project.
   - If dbt prints **New version available**, ignore it. Don't run `dbt system update`.

## Part 2: Clone your project and create a branch

1. Go to your home directory and run the **Git Clone Command** from your 1Password link:

   ```bash
   cd ~
   <paste your Git Clone Command here>
   cd ~/lab-dbt
   ```

2. Work on your own branch, so `main` stays as the template left it:

   ```bash
   git switch -c <firstname>_<lastname>_wizard
   ```

3. Look around: `ls models/staging` lists the staging models and `cat dbt_project.yml`
   shows the project configuration.

> **Checkpoint:** You are in your clone, on your own branch.

## Part 3: Connect dbt to BigQuery

Your workstation already has a dbt profile at `~/.dbt/profiles.yml`, written when the lab was
launched. It holds your non-secret connection details and points at a key file that you
create now.

1. Look at the profile:

   ```bash
   cat ~/.dbt/profiles.yml
   ```

   It looks like this, with your own values:

   ```yaml
   default:
     target: dev
     outputs:
       dev:
         type: bigquery
         method: service-account
         project: "<your project>"
         dataset: "<your BigQuery dbt Dataset>"
         keyfile: "/home/ubuntu/.dbt/bigquery_key.json"
         location: "<your location>"
         threads: 4
   ```

2. Create the key file from the **BigQuery Service Account JSON** field in your 1Password link. It is a JSON document that starts with `{` and ends with `}`; copy all of it.
   Run this, paste the key, press **Enter**, then press **CTRL + D**:

   ```bash
   cat > ~/.dbt/bigquery_key.json
   ```

3. Make the key readable only by you:

   ```bash
   chmod 600 ~/.dbt/bigquery_key.json
   ```

4. Check the connection from inside your project:

   ```bash
   dbtf debug
   ```

   The connection test must be **OK**. If it fails, re-create the key file (an incomplete paste
   is the usual cause) or ask the instructor to check your provisioned access.

> **Checkpoint:** `dbtf debug` connects to your BigQuery target.

## Part 4: Configure and inspect the source

1. Record these identifiers. Copy the actual names from your profile, your credentials and the Fivetran schema configuration; do not infer them from another attendee's lab.

| Placeholder | Your value |
|---|---|
| `<SOURCE_DATABASE>` | The BigQuery Project ID containing the synced source dataset |
| `<SOURCE_SCHEMA>` | The exact Fivetran dataset, including the assigned prefix, your name and source-schema suffix |
| `<DEV_DATABASE>` | The `project` in your `~/.dbt/profiles.yml` |
| `<DEV_SCHEMA>` | The `dataset` in your `~/.dbt/profiles.yml`: your **BigQuery dbt Dataset**, for example `dbt_bqp042` |
| Location | The `location` in your `~/.dbt/profiles.yml`; the same as the source dataset |

2. Inspect the template's staging SQL and source YAML. This exercise uses `stg_newsapi__top_headlines`, `stg_newsapi__sources`. The source definition reads `source_database` and `source_schema` from project variables. Set both explicitly; do not rely on a destination-specific default.
3. Update `dbt_project.yml` in your clone: keep the project name `newsapi_lab`, profile and paths, set both source variables, add `review_threshold: 40`, retain the staging view configuration and add marts as views. Replace the placeholders with your actual identifiers. Preserve any additional instructor-provided configuration.

4. Verify the NewsAPI source contract, under **Source contract** in your generated copy's `README.md`. The standard SDK lab has two tables. Keep `newsapi_include_everything: false` unless the AI Plugin lab's `everything` table has synced with the documented columns. AI-generated connectors may use different names; map those in your generated copy's staging models with the instructor before proceeding. Do not enable a missing table. Source IDs and directory matches are allowed to be missing.

Use this complete minimal configuration as a reference for the standard template; preserve extra settings if your instructor has customized the project:

```yaml
name: newsapi_lab
version: '1.0.0'
profile: default
require-dbt-version: [">=1.9.0", "<3.0.0"]
model-paths: [models]
test-paths: [tests]
macro-paths: [macros]
vars:
  source_database: '<SOURCE_DATABASE>'
  source_schema: '<SOURCE_SCHEMA>'
  review_threshold: 40
  newsapi_include_everything: false
models:
  newsapi_lab:
    staging:
      +materialized: view
      +schema: staging
    marts:
      +materialized: view
```

5. Build only the staging inputs needed for this exercise:

```bash
dbtf build --select stg_newsapi__top_headlines stg_newsapi__sources
```

If you enabled Everything, also run `dbtf build --select stg_newsapi__everything` and require its URL key tests to pass.

6. Resolve failures before continuing. Confirm the built staging relations are in your development target plus `_staging`. The source can legitimately be empty (especially NewsAPI); a successful zero-row build is not evidence of a populated pipeline. Check the Fivetran sync status and discuss empty inputs with the instructor.

   > **Note:** The build can finish with a warning that the `marts` configuration path in
   > `dbt_project.yml` is unused (`UnusedResourceConfigPath`). This is expected: the
   > `models/marts` folder doesn't exist until the Wizard creates it in Part 5. You can ignore it.

## Part 5: Build the marts with the dbt Wizard CLI

**Business question:** News source coverage. Coverage is limited to the configured API endpoints, filters and synced rows; it is not the complete news universe.

Use these files:

| File | Purpose |
|---|---|
| `models/marts/fct_newsapi_articles.sql` | Row-level fact view |
| `models/marts/mart_newsapi_source_coverage.sql` | Business-facing mart view |
| `models/marts/_newsapi__addon_models.yml` | Model descriptions and generic data tests |
| `tests/assert_newsapi_addon.sql` | Singular reconciliation test; returns rows only when an invariant fails |

**Model requirements**

- Build `fct_newsapi_articles` using `top_headlines`, plus `everything` only when `newsapi_include_everything` is true. Deduplicate by URL: newest publication, then newest synced timestamp, then Top Headlines before Everything. Keep null timestamps last. The per-endpoint URL key tests must pass first.
- Left join the source directory on source ID. Retain null/unmatched IDs; do not add a strict source-ID relationship test. The directory can be filtered differently from articles.
- Set `source_key` to `id:` plus the source ID or `missing:` for null IDs. All missing IDs share this explicit bucket; it does not represent one publisher. Prefer the directory name, then article source name, then `Unknown` for display.
- Include URL, source ID/key/name, category, language, country, publication time, title, directory match flag, title length and synced timestamp. `short_title` means title length less than `review_threshold` (initially 40); preserve null titles as unknown.
- Build `mart_newsapi_source_coverage` at one row per source key. Report an example source name, article count, matched articles, short-title count, missing-title count and first/last publication times. Do not group by changing display names.
- Test unique/non-null article URLs and summary keys, non-null directory-match flags and counts, and reconcile summary article/match counts to the fact. Do not drop unmatched articles or count a URL twice across endpoints.

1. From your project directory, parse the project. Wizard reads the compiled project in
   `target/`, so it needs this first:

   ```bash
   dbtf parse
   ```

2. Start an interactive Wizard session in the project directory:

   ```bash
   wizard
   ```

3. Paste the model requirements above, followed by this prompt, and press **Enter**:

```text
Inspect the existing newsapi staging models and source definitions first.
Create only these four files:
models/marts/fct_newsapi_articles.sql
models/marts/mart_newsapi_source_coverage.sql
models/marts/_newsapi__addon_models.yml
tests/assert_newsapi_addon.sql

Use BigQuery SQL and ref() dependencies, view materializations and built-in dbt tests.
Follow the Model requirements immediately above (paste them with this prompt).
Read review_threshold from dbt_project.yml with var('review_threshold').
This project runs on dbt Fusion v2: nest generic test parameters such as `to`
and `field` under `arguments:` in YAML.
Preserve existing staging, sources, project configuration and packages.
Document grains, units, null handling and the limits of the review rule.
Propose the files and explain their logic before editing. Do not run commands,
change settings, commit or push. Do not request credentials or warehouse-console access.
```

> **BigQuery syntax:** A reconciliation SELECT that uses `WHERE` must include a `FROM` clause. For a scalar comparison with no input relation, use `from (select 1) as singleton` before `where`. Keep existing model-backed `FROM` clauses.

4. Review the proposed joins, grain, expressions, tests and file paths. Ask Wizard to correct
   discrepancies before it edits anything.
5. When Wizard asks to create or change files, approve only the four exercise files. Decline
   any other edit, and any command it proposes to run: you run dbt yourself in Part 6.
6. Leave the session (type `/` to see Wizard's commands, or press **CTRL + C**), then review
   what changed:

   ```bash
   git status
   git diff
   ```

   Only `dbt_project.yml` (your changes from Part 4) and the four new files should appear.
   Restore anything else with `git checkout -- <file>`.

7. See how the models depend on each other before building them:

   ```bash
   dbtf ls --select +mart_newsapi_source_coverage --resource-type model
   ```

## Part 6: Build and validate

1. Inspect the resolved targets before executing:

   ```bash
   dbtf ls --select +mart_newsapi_source_coverage --resource-type model --output json --output-keys name database schema alias
   ```

2. Confirm every selected model targets `<DEV_DATABASE>`. The staging views use `<DEV_SCHEMA>_staging` and the two marts use `<DEV_SCHEMA>`. Correct your profile if the target differs.
3. Build the mart, its ancestors and associated tests:

   ```bash
   dbtf build --select +mart_newsapi_source_coverage
   ```

   > If the build stops while parsing with `dbt1159 Deprecated test arguments ... at top-level`,
   > a generic test's `to` and `field` sit directly under the test name, the dbt 1.x layout.
   > Nest them under `arguments:`, as in
   > `relationships: {arguments: {to: ref('model_name'), field: key_column}}`, and build again.

4. Require a successful final result. Read failing test output and repair the model or
   assumptions; do not remove tests merely to get a green run. You can ask Wizard to help
   diagnose a failure. Verify the singular reconciliation test was selected. If it was not,
   run it explicitly:

   ```bash
   dbtf test --select assert_newsapi_addon
   ```

5. Run a bounded aggregate check and record the result as your baseline:

   ```bash
   dbtf show --inline "select coalesce(sum(article_count), 0) as articles, coalesce(sum(matched_articles), 0) as matched_articles, coalesce(sum(short_title_count), 0) as short_titles, coalesce(sum(missing_title_count), 0) as missing_titles from {{ ref('mart_newsapi_source_coverage') }}" --limit 1
   ```

   Do not assume fixed row counts: each lab's source/filter/sync state can differ.

> **Checkpoint:** The selected models and tests pass, the grain/reconciliation checks hold,
> and you have recorded baseline aggregates.

## Part 7: Test a controlled change

1. Temporarily change `review_threshold` in `dbt_project.yml` from `40` to `60`.
   This changes the illustrative review rule without updating source data.
2. Run the build and aggregate commands from Part 6 again. Record the changed flag count.
   Row counts must remain unchanged; a flag count can stay the same if no values cross the
   threshold.
3. Restore `review_threshold: 40`, rebuild and rerun the aggregate check. Confirm the
   baseline business results return, and that `git diff dbt_project.yml` no longer shows
   the temporary value.

| Run | Aggregate result |
|---|---|
| Baseline | |
| Changed threshold | |
| Restored threshold | |

## Part 8: View your data in BigQuery with DBeaver

You don't have BigQuery Studio access in this lab. Instead, use **DBeaver**, already
installed on your workstation, with the same service-account key dbt uses.

1. On the workstation desktop, open **DBeaver** from the applications menu. If it asks to
   create a sample database or check for updates, decline.
2. Click **Database → New Database Connection**, search for **BigQuery**, select
   **Google BigQuery** and click **Next**.
3. Fill in the connection:
   - **Project:** your **BigQuery Project ID**
   - **Authentication:** **Service-based** (service-account key file)
   - **Key path:** `/home/ubuntu/.dbt/bigquery_key.json`, the file you created in Part 3
   - Leave **Additional project(s)** empty.
4. Click **Test Connection**. If DBeaver offers to download the BigQuery driver files,
   click **Download**. Wait for **Connected**, then click **Finish**.
5. In the **Database Navigator**, expand the connection and your project. Find
   `<DEV_SCHEMA>_staging` with the staging views and `<DEV_SCHEMA>` with your marts.
6. Double-click your mart and open its **Data** tab to see its rows.
7. Open **SQL Editor → New SQL script** for this connection and run:

   ```sql
   select *
   from `<DEV_DATABASE>.<DEV_SCHEMA>.mart_newsapi_source_coverage`
   limit 100;
   ```

8. Run the aggregate check from Part 6 here too, replacing the `{{ ref(...) }}` with
   `` `<DEV_DATABASE>.<DEV_SCHEMA>.<model name>` ``. The result should match what `dbtf show`
   returned.

> DBeaver keeps only the path to your key file, not a copy of the key. Don't export the
> connection or share your DBeaver workspace.

**Checkpoint:** You can see the marts dbt built, and their rows, in DBeaver.

## Part 9: Commit and push your work

1. Check that only the exercise files changed and that no key file is in the project:

   ```bash
   git status
   ```

2. Commit and push your branch:

   ```bash
   git add dbt_project.yml models/marts/fct_newsapi_articles.sql models/marts/mart_newsapi_source_coverage.sql models/marts/_newsapi__addon_models.yml tests/assert_newsapi_addon.sql
   git commit -m "Add newsapi marts with dbt Wizard"
   git push -u origin <firstname>_<lastname>_wizard
   ```

> **Checkpoint:** Your branch, with the four exercise files and the restored threshold, is in
> your repository.

## What you did

You connected dbt Fusion on a workstation to your personal BigQuery target, used the dbt
Wizard CLI to turn source observations into tested marts, checked a controlled change to the
business rule, looked at the results in DBeaver and pushed your work.
You can explain the grain, null handling and limits of the business rule.

## References

- [Use dbt Wizard locally](https://docs.getdbt.com/docs/dbt-ai/wizard-quickstart)
- [dbt Wizard command reference](https://docs.getdbt.com/docs/dbt-ai/wizard-cli-reference)
- [dbt Platform edition of this worksheet](../../dbt_platform/newsapi/bigquery_wizard_dbt_platform_hands_on_lab.md)
