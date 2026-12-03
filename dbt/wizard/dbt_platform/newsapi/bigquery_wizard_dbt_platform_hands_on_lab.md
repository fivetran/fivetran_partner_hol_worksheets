# dbt Platform add-on: NewsAPI / Connector SDK — BigQuery with dbt Wizard

*October 2026. This worksheet starts after the source lab's initial sync and follows the dbt Platform portion of the Fivetran + dbt lab. It ends with a deployment job; no Cortex or destination-console exercise is included.*

## Objective

Build **News source coverage** from the synced NewsAPI / Connector SDK data. Configure your personal development target, create two tested marts with dbt Wizard, compare dbt State decisions, then run a job from your working branch in an isolated deployment target.

## Requirements and instructor preparation

- Complete the source lab and successfully sync `top_headlines` and `sources` (and optionally `everything`) into your own destination. Use **Fivetran → Connection → Schema** to confirm names and selected columns.
- Accept the invitation to the provisioned dbt Platform project, with a Developer seat and Git access to a generated copy of `dbt-newsapi-lab`. The instructor provides project-scoped environment/job creation permissions and an approved deployment connection profile.
- The instructor enables dbt v2 and State for the session and makes dbt Wizard available. If a required feature is unavailable, resolve it with the instructor; do not start a trial or change shared account settings.
- The connection must read the landing data and create models in your development/deployment targets and their `_staging` schemas/datasets. Credentials belong only in the provisioned credential forms, never in SQL, YAML, prompts or Git.
- All destination data previews are instructor-led. No BigQuery Studio access is provided or needed. Perform the validation commands below in **dbt Studio**. Local DuckDB previews from the SDK lab remain hands-on.

## Part 1: Access dbt Platform and isolate your work

1. Accept your dbt Platform lab invitation, complete registration and select the project named `LAB_DBT...` assigned by your instructor. Do not create a trial or use another lab's project.
2. Open **Your profile → Credentials → your assigned project**. Alternatively, from Studio's **Status: Disconnected** menu, open **Edit environment**, find **Connection → User credentials**, and follow the **profile page** link. Use that link only to reach your personal credentials; do not edit the shared environment or connection. Personal credentials apply to your dbt login, so each participant must use their own login.
3. Under **Credentials for project**, click **Edit**. Verify that the **Project ID** is `fivetran-hands-on-lab` and **Service Account JSON** is selected. LabStudios configures the runner service account on the existing BigQuery connection; do not upload your Fivetran destination key. If the project or authentication method differs, ask the instructor to check the provisioned connection.
4. In **Dataset**, enter the **BigQuery dbt dataset** from your assigned 1Password lab item, such as `dbt_bqp042`. Use your participant-specific dbt dataset, not the Fivetran source dataset or another attendee's dataset. Leave **Target name** and the other settings unchanged.
5. Click **Test connection**. Wait for setup and connection testing to finish, and confirm that **Complete** is green. Then click **Save** and wait for the green **Saved** confirmation.
6. Return to **Studio**. Its status may show **Parsing** and **Checking connection** while it starts. Wait until the status is green and **Connected** before continuing. If it stays **Disconnected**, open the **⋯** menu at the bottom right and choose **Restart Studio** (if Studio's status bar still shows **Disconnected** even though commands run normally in Part 4, you can ignore the badge; if testing fails, ask the instructor to troubleshoot the provisioned connection). Attendees do not need BigQuery Studio, Google Cloud Console or IAM access.
7. Select the **`lab-work`** branch (**Change branch → `lab-work`**) and work on it throughout the exercise. If your instructor gives you a different branch, such as a personal branch `<firstname>_<lastname>_dbt_addon`, use that one instead.
8. Open **dbt version → Personal version override**, select the instructor-approved **v2 Stable** runtime, and save/restart. Do not edit the shared Development environment. Confirm the actual runtime in command logs; UI wording can change.

> **Checkpoint:** Studio connects to your assigned BigQuery target, your working branch (`lab-work` unless your instructor said otherwise) is selected and the runtime is confirmed.

## Part 2: Configure and inspect the source

1. Record these identifiers. Copy the actual names from your credentials and Fivetran schema configuration; do not infer them from another attendee's lab.

| Placeholder | Your value |
|---|---|
| `<SOURCE_DATABASE>` | The BigQuery Project ID containing the synced source dataset |
| `<SOURCE_SCHEMA>` | The exact Fivetran dataset, including the assigned prefix, your name and SDK connection suffix |
| `<DEV_DATABASE>` | The BigQuery project configured in dbt |
| `<DEV_SCHEMA>` | Your assigned dataset, for example `dbt_bqp042` |
| `<DEPLOY_SCHEMA>` | Your assigned separate deployment dataset, for example `dbt_bqp042_prod` |
| Location | Same as the source and output datasets; use the provisioned connection |

2. Inspect the template's staging SQL and source YAML. This exercise uses `stg_newsapi__top_headlines`, `stg_newsapi__sources`. The source definition reads `source_database` and `source_schema` from project variables. Set both explicitly; do not rely on a destination-specific default.
3. Update `dbt_project.yml` on your working branch: keep the project name `newsapi_lab`, profile and paths, set both source variables, add `review_threshold: 40`, retain the staging view configuration and add marts as views. Replace the placeholders with your actual identifiers. Preserve any additional instructor-provided configuration.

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
dbt build --select stg_newsapi__top_headlines stg_newsapi__sources
```

If you enabled Everything, also run `dbt build --select stg_newsapi__everything` and require its URL key tests to pass.

6. Resolve failures before continuing. Confirm the built staging relations are in your development target plus `_staging`. The source can legitimately be empty (especially NewsAPI); a successful zero-row build is not evidence of a populated pipeline. Check the Fivetran sync status and discuss empty inputs with the instructor.

## Part 3: Build the marts with dbt Wizard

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

1. Open **dbt Wizard** in Studio and keep **Ask for approval** enabled.
2. Paste the model requirements above followed by this prompt:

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

3. Review the proposed joins, grain, expressions, tests and file paths. Ask Wizard to correct discrepancies before approving edits.
4. Approve only the four exercise files. Inspect the diff and confirm the earlier project-variable changes are still yours. Keep unrelated files unchanged.
5. Inspect **Lineage** for both marts (if the default `2+...+2` selector stops before the source, enter `+mart_newsapi_source_coverage` in the selector box and click **Update Graph**). Explain the dependencies before running commands.

> **BigQuery syntax:** A reconciliation SELECT that uses `WHERE` must include a `FROM` clause. For a scalar comparison with no input relation, use `from (select 1) as singleton` before `where`. Keep existing model-backed `FROM` clauses.

## Part 4: Build and validate

1. Open the **Commands** tab in Studio's bottom panel (Studio may open on **dbt Wizard** by default) and inspect the resolved targets before executing:

```bash
dbt ls --select +mart_newsapi_source_coverage --resource-type model --output json --output-keys name database schema alias
```

2. Confirm every selected model targets `<DEV_DATABASE>`. The staging views use `<DEV_SCHEMA>_staging` and the two marts use `<DEV_SCHEMA>`. Correct your own credentials if the target differs.
3. Build the mart, its ancestors and associated tests:

```bash
dbt build --select +mart_newsapi_source_coverage
```

   > If the build stops while parsing with `dbt1159 Deprecated test arguments ... at top-level`,
   > a generic test's `to` and `field` sit directly under the test name, the dbt 1.x layout.
   > Nest them under `arguments:`, as in
   > `relationships: {arguments: {to: ref('model_name'), field: key_column}}`, and build again.

4. Require a successful final result. Read failing test output and repair the model or assumptions; do not remove tests merely to get a green run. Verify the singular reconciliation test was selected. If it was not, run it explicitly:

```bash
dbt test --select assert_newsapi_addon
```

5. Run a bounded aggregate check in dbt Studio and record the result as your baseline:

```bash
dbt show --inline "select coalesce(sum(article_count), 0) as articles, coalesce(sum(matched_articles), 0) as matched_articles, coalesce(sum(short_title_count), 0) as short_titles, coalesce(sum(missing_title_count), 0) as missing_titles from {{ ref('mart_newsapi_source_coverage') }}" --limit 1
```

These are aggregate validation results through the dbt connection, not a request to open the destination console. If a row preview is useful, the instructor demonstrates it using their own access. Do not assume fixed row counts: each lab's source/filter/sync state can differ.

> **Checkpoint:** The selected models and tests pass, the grain/reconciliation checks hold, and you have recorded baseline aggregates.

## Part 5: Compare dbt State decisions

1. Under **Your profile → Credentials → this project → User development settings**, enable **dbt State**, save, then open **⋯ → Restart Studio**. Preserve your target and credentials.
2. Run the exact build command from Part 4. Read the execution logs to confirm the runtime and that State is enabled. Record models built/reused and tests executed/reused separately.
3. Without changing code, variables or source data, run the same command again. Compare State's decisions; elapsed time alone is not proof of reuse.
4. Temporarily change `review_threshold` in your project from `40` to `60`. This changes the illustrative review rule without updating source data.
5. Run the same focused build and aggregate query again. Record the changed flag count and State decisions. Row counts must remain unchanged; a flag count can stay the same if no values cross the threshold.
6. Restore `review_threshold: 40`, rebuild and rerun the aggregate check. Confirm the baseline business results return. Verify the temporary value is absent from the diff before committing.

| Run | Models built | Models reused | Tests executed | Tests reused | Aggregate result |
|---|---|---|---|---|---|
| Baseline with State | | | | | |
| Unchanged rerun | | | | | |
| Changed threshold | | | | | |
| Restored threshold | | | | | |

Views can expose changed upstream values without rebuilding their definitions. Reused test results were not freshly executed. This exercise changes code on a stable source; it does not prove live freshness detection. If a live NewsAPI sync changes the input during comparison, establish a new baseline and repeat with a stable source.

## Part 6: Create an isolated deployment environment and job

### Prepare the branch and target

1. Create `macros/log_newsapi_review_totals.sql` using the helper in the **Deployment validation helper**. Run `dbt run-operation log_newsapi_review_totals` in Studio and confirm its totals match your restored baseline. This helper logs the totals and effective target through the current connection.
2. Review `dbt_project.yml`, the four model/test files and the new macro. Commit and push only those changes to your working branch, plus any instructor-reviewed NewsAPI column mappings if needed. Exclude unrelated changes and all credentials.
3. Use **Go to repository** to verify the remote branch has the final SQL, YAML, test and macro files and the restored threshold. Record the exact branch and commit SHA as `<DEPLOY_BRANCH>` and `<DEPLOY_COMMIT>`.
4. Confirm `<DEPLOY_SCHEMA>` is separate from your Studio target and other attendees' targets. Ask the instructor to provide a dedicated deployment connection profile that can read the source and create the deployment marts and staging views. Personal Studio credentials do not automatically configure deployment credentials.

### Configure the environment

1. Select **Orchestration → Environments → Create environment**. Name it `newsapi_deploy_<firstname>_<lastname>`, select **Deployment** and explicitly choose **General** as the deployment type. Do not change shared Staging/Production designations.
2. Select **v2 Stable**, enable **dbt State**, and choose **Only run on a custom branch** with `<DEPLOY_BRANCH>`.
3. Assign the instructor-approved connection profile. Verify its effective project, dataset and location match your recorded deployment target. Use the provisioned BigQuery runner connection; do not replace its service-account key. If the profile or permissions are unavailable, have the instructor resolve them before proceeding.
4. Save, reopen the environment and confirm General type, branch, runtime, State and profile. A unique name alone does not isolate database writes; the profile target must also be yours.

### Create and run the job

1. From your environment, choose **Create job → Deploy job**, name it `newsapi_build_<firstname>_<lastname>` and confirm the environment is yours.
2. Replace the unrestricted default build command with:

```bash
dbt build --select +mart_newsapi_source_coverage
```

3. Add `dbt run-operation log_newsapi_review_totals` as the second job command. The deployment job form rejected the inline `dbt show` command during the live BigQuery walkthrough; this macro logs the same aggregate check through the job's own target and credentials.
4. Inherit the runtime and State settings from the environment. Keep **Compare changes against** at **No deferral** for this exercise. Keep source-freshness execution off. Turn off scheduled and job-completion triggers. Save and recheck the job settings.
5. Click **Run now** once and wait for the final result. Confirm the Git commit is `<DEPLOY_COMMIT>`, the logs show the expected runtime/State setting, the source variables resolve correctly and output relations use your deployment schema/dataset (plus `_staging` for staging).
6. Compare the aggregate output with the restored Studio baseline. Record the run URL, final status, executed/reused counts and comparison result. If results differ, investigate source changes, target/profile or remote commit before rerunning.
7. Leave automatic triggers off. Do not merge your branch or alter other learners' resources as part of this exercise.

> **Checkpoint:** A manually triggered job ran your verified Git commit in your isolated deployment target, and its tests and aggregate output support the result.

## What you did

You configured a personal dbt Platform target, turned source observations into tested marts, compared State decisions under a controlled change, restored the baseline and verified a deployment job. You can explain the grain, null handling and limits of the business rule.

## References

- [Connector SDK source lab](../../../../connector_sdk/connector_sdk_hands_on_lab.md)
- [Reference Platform workflow, Parts 5–7](../../../../transformations/fivetran_dbt_snowflake_hands_on_lab.md#part-5-accessing-dbt-platform)
- [dbt State](https://docs.getdbt.com/docs/deploy/dbt-state-about)
- [Deployment environments](https://docs.getdbt.com/docs/deploy/deploy-environments)
- [dbt Wizard in Studio](https://docs.getdbt.com/docs/platform/wizard-platform)

## Deployment validation helper

### `macros/log_newsapi_review_totals.sql`

```sql
{% macro log_newsapi_review_totals() %}
  {% set sql %}
    select coalesce(sum(article_count), 0) as articles, coalesce(sum(matched_articles), 0) as matched_articles, coalesce(sum(short_title_count), 0) as short_titles, coalesce(sum(missing_title_count), 0) as missing_titles from {{ ref('mart_newsapi_source_coverage') }}
  {% endset %}
  {% if execute %}
    {% set results = run_query(sql) %}
    {% for row in results.rows %}
      {{ log('Newsapi totals: articles=' ~ row[0] ~ ', matched_articles=' ~ row[1] ~ ', short_titles=' ~ row[2] ~ ', missing_titles=' ~ row[3], info=true) }}
    {% endfor %}
    {{ log('Deployment target: ' ~ target.database ~ '.' ~ target.schema, info=true) }}
  {% endif %}
{% endmacro %}
```
