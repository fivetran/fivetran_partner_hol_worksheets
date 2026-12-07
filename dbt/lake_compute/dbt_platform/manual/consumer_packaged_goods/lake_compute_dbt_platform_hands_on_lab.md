# Lake Compute sidecar on dbt Platform: Consumer Packaged Goods

*November 2026. Fivetran Managed Data Lake Service on Amazon S3 and Snowflake, with dbt
Platform running your models on Snowflake and on Fivetran Lake Compute, its second adapter.*

Thank you for registering for our hands-on lab. This worksheet provides all the information
you need. Please read through the requirements first. If you can't meet them, let us know
and we'll rebook you for another workshop.

---

## Objective

Land the Consumer Packaged Goods data in a Managed Data Lake on Amazon S3, then build
**Stockout review** in dbt Platform with two adapters in one project: Snowflake
stages the data as Iceberg tables, and Fivetran Lake Compute builds two tested marts next to
your lake. Run the same models from a Production job, then query every layer from Snowflake.

## Requirements

- Web browser (Chrome)
- No local software installation is required.
   - Fivetran, Snowflake and dbt Platform all run in your browser.

## Housekeeping

- You will receive an invitation to the **MDLS_HANDS_ON_LAB** Fivetran account.
- **Do not set up a new account or trial** — you will receive an invite to a dedicated
  Fivetran account prior to the lab.
- Confirm that you have received the invite. It is sent to the email address you used
  to sign up for this lab and originates from `notifications@fivetran.com`.
- You will also receive an invitation to **dbt Platform**. Accept it with the same email
  address. Your own dbt project has already been created for you.

## What you'll do in this lab

1. Set up a Managed Data Lake destination on Amazon S3, with Lake Compute turned on
2. Set up a connector to send the Consumer Packaged Goods data to the data lake
3. Connect Snowflake to your lake through a catalog-linked database
4. Create your Lake Compute token
5. Set up dbt Platform: your development credentials and your token
6. Stage the data on Snowflake as Iceberg tables
7. Build two tested marts on Lake Compute
8. Run the same build from a Production job
9. Query the staging tables and the marts from Snowflake

---

## Part 0: Credentials

All of these are provided by your instructor via a 1Password link.

### Snowflake

- **Snowflake Hostname**, **Snowflake User** and **Snowflake Password**, for signing in to
  the Snowflake web UI.
- **Snowflake Private Key**: dbt Platform signs in to Snowflake with this key pair, not with
  your password.
- **Snowflake Role** and **Snowflake Warehouse**.
- **Snowflake Dev Database** and **Snowflake Prod Database**: where your dbt models are built,
  from Studio and from the Production job.

### Postgres

- The source database credentials.

### Amazon S3

- **S3 Bucket**, **S3 Region**, **S3 Role ARN** and **S3 Prefix Path**.
   - The role and the prefix are yours alone: the role can only read and write under your
     prefix in the lab bucket.

### Fivetran destination

- **Fivetran Destination**: the name of the destination created for you when the lab
  was launched. It starts with `lbs_mdls_`. You open it in Part 2, and it is the only
  destination you set up in this lab.

### dbt Platform

- **dbt Platform Project** and **dbt Platform Project URL**: your own dbt project. Nobody
  else works in it.
- **dbt Repository URL**: your own copy of the Consumer Packaged Goods dbt project on GitHub, already
  connected to your dbt project.

### Your three secrets

Three secrets pass through your clipboard in Parts 4 to 7. Each is used in one place:

| Secret | Where it comes from | Where it goes |
|---|---|---|
| Catalog client secret | Fivetran **Catalog integration → Snowflake** SQL (Part 4) | Your Snowflake `CREATE CATALOG INTEGRATION` statement (Part 4) |
| Lake Compute token | Fivetran **Compute → Compute Token** (Part 5) | `DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN` in dbt Platform (Part 7) |
| Snowflake Private Key | Your 1Password link | **Your profile → Credentials** in dbt Platform (Part 6.1) |

---

## Part 1: Accessing the provided resources

1. Accept your Fivetran invitation and log in at `https://fivetran.com/login`.
   - If you are new to Fivetran, open the invitation email from `notifications@fivetran.com`,
     click **Accept Invite** and set a password. **Do not sign up for a new account or trial.**
   - The set-password page appears only the first time you open the invite link. If you open
     it again and land on the login screen without having set a password, click **Forgot your
     password?** to set one.
   - If you already have a Fivetran account, sign in with those credentials.
2. If you belong to more than one Fivetran account, switch to `MDLS_HANDS_ON_LAB` via the
   drop-down menu in the top left. New users land directly in the lab account (with no
   account drop-down).
3. Log in to Snowflake.
   - Open the **Snowflake Hostname** from your 1Password link.
   - Ignore **Sign in using OKTA SSO**. Enter your **Snowflake User** and
     **Snowflake Password** and click **Sign in**.

   > **MFA enrollment:** Snowflake requires multi-factor authentication for password
   > sign-ins. The first time you sign in, Snowflake will prompt you to enroll and
   > offer several options. We recommend choosing **Passkey**. Complete the enrollment
   > before continuing.

4. Accept your dbt Platform invitation, then open the **dbt Platform Project URL** from your
   1Password link. It opens the project's **Run history** page; open the project selector in
   the top-left sidebar to check that the full name matches your **dbt Platform Project**
   field.

**Checkpoint:** You are signed in to Fivetran, Snowflake and dbt Platform, each in its own
browser tab. Keep all three open — you will move between them.

---

## Part 2: Setting up the data lake destination

We'll begin by setting up a Managed Data Lake destination.

1. Navigate to the **Destinations** tab in the left-hand navigation.
2. Find the destination named in the **Fivetran Destination** field of your 1Password
   link (it starts with `lbs_mdls_`). It was created for you when the lab was launched
   and shows as **Incomplete** until you finish setting it up. Click it.

   > **Make sure it's yours.** Your destination is the only one that has been given
   > access to your S3 role and prefix; anyone else's will fail its setup tests.

3. Three Fivetran Managed Data Lake Service options appear. Select the
   **S3 Data Lake** option by clicking its **Set up** button.
4. For **Bucket**, enter the **S3 Bucket** value from your 1Password link.
5. For **Fivetran Role ARN**, enter the **S3 Role ARN** value from your 1Password link.
6. For **S3 Prefix Path**, enter the **S3 Prefix Path** value from your 1Password link.
   Use it exactly as given: your role can only write under this prefix, so any other value
   fails the setup tests.

   > **Note — this field is immutable.** The prefix path cannot be changed after the
   > destination is created. The same is true of the bucket and the region. Getting it
   > wrong means recreating the destination, so check your spelling now.

7. There is no **S3 Bucket Region** field to set — Fivetran detects the bucket's region
   (`us-west-2`, your **S3 Region** value) automatically during **Save & Test**. Leave
   **AWS Region** under Fivetran processing cloud provider at its default. (Lake Compute
   runs in `us-east-1` and `us-west-2` only.)
8. Leave **Update AWS Glue Catalog** and **Update Databricks Unity Catalog** off. Snowflake
   reads the **Fivetran Catalog** directly.
9. Turn on **Enable Lake Compute** (Public Preview). This lets dbt run models on the Iceberg data in
   this lake and write them back to it. You'll create your token in Part 5.
10. Leave **Write Delta Format** off and the remaining options at their defaults.
11. Click **Save & Test**.

   > If the AWS access test fails, check that you opened your own destination and that
   > the bucket, role ARN and prefix match your 1Password link, then confirm with your
   > instructor that your destination was given access to your role.

12. Let the setup tests run. For S3 these are **Input fields validation test**,
    **Storage region test**, **AWS Read and write access test**,
    **Fivetran Catalog Access Test**, **Bucket Region Test**, and **S3 Private Link Test**
    (skipped).
13. Once the tests complete successfully, click **View Destination**.

**Checkpoint:** All setup tests show green, and your destination appears in the
Destinations list under the name in your **Fivetran Destination** field. Every Managed
Data Lake destination is provisioned with the **Fivetran Catalog** automatically. Snowflake
and Lake Compute both use it.

---

## Part 3: Creating a connector

Now we'll create a connector to sync the Consumer Packaged Goods data into your managed data lake in S3.

1. Navigate to the **Connections** tab. (You can ignore the paused
   `fivetran_metadata_<group>` connection already listed — that is the automatic Fivetran
   Platform connector.)
2. Click **Add Connection**.
3. Search for **PostgreSQL**, hover over it and click **Set up**.
4. If prompted to choose a destination, select the one from Part 2 (matching your
   **Fivetran Destination** field); if you only have access to one destination, Fivetran
   preselects it automatically.
5. Step through the five-step PostgreSQL setup wizard (click **Next** or **Save and
   continue** on each step):
   - **Prerequisites:** review and continue.
   - **Connection name:** select **Fivetran naming** (the default is Source naming). Set
     **Destination schema prefix** (default `postgres`) to `<firstname>_<lastname>_pg`.

     > Write this value down. Fivetran combines it with the source schema name to form the
     > schema your dbt project reads: `<firstname>_<lastname>_pg_consumer_packaged_goods`.

   - **Networking:** make sure **Connect directly** is selected.
   - **Database access:** enter the PostgreSQL credentials from your 1Password link. For
     **Authentication Method**, select **Username and password**.
   - **Incremental sync:** for **Incremental sync method** (default **Logical Replication**),
     select **Query-Based**. Leave the **Capture Deletes** toggle on (it is enabled by
     default and cannot be turned off later).
     - *Context:* PostgreSQL's older XMIN and Fivetran Teleport Sync methods have been
       sunset and replaced by **Query-Based** change data capture.
6. Click **Save & Test**.
7. When prompted for the TLS certificate, select the certificate using its radio button,
   then click **Confirm**.
8. Wait for the setup tests to complete, then click **Continue**.
9. Fivetran now fetches all tables, schemas, and columns for the provided database.
10. Make sure the `consumer_packaged_goods` schema and all of its tables are selected.
11. Click **Save & Continue**.
12. For handling schema changes, select **Allow all**.
13. Click **Start Initial Sync** (if a Fivetran promo popover intercepts your first click,
    dismiss it and click **Start Initial Sync** again).
14. Wait for the sync to complete.

**Checkpoint:** The connection shows a completed initial sync of the `consumer_packaged_goods` schema.
Fivetran has written each table to
`s3://<S3 Bucket>/<S3 Prefix Path>/<firstname>_<lastname>_pg_consumer_packaged_goods/<table>/`
(for example `.../cpg_records/`) as Parquet files with Iceberg metadata.

---

## Part 4: Connect Snowflake to your lake

Snowflake reads the Fivetran Catalog through a **catalog integration** and a
**catalog-linked database**. Your dbt project reads its sources from that database, and Lake
Compute uses the same catalog integration to make the marts it builds visible in Snowflake.

### 4.1 Collect the catalog values from Fivetran

1. In Fivetran, open **Destinations** and click your destination.
2. Click the **Catalog integration** tab, then the **Snowflake** tab. Fivetran generates a
   complete `CREATE CATALOG INTEGRATION` statement with your values filled in.

   > **The client secret is displayed once.** Copy the whole statement right away. On a
   > later visit, `OAUTH_CLIENT_SECRET` displays as `'********'` and running it fails with
   > `unauthorized_client`. If you see asterisks, click **Regenerate client secret** and
   > copy the new statement (regenerating immediately breaks any catalog integration that
   > uses the old secret).

### 4.2 Create the catalog integration and your landing database

1. In Snowflake, click **Create → SQL file** (this opens an editor in **Workspaces**).
   Rename the file to `<firstname>_<lastname>_lake_compute` from its right-click menu.
2. Paste the statement from Fivetran and make **both** edits below before running it:
   - Replace `{fivetran_delivered_schema_name}` with your connector's schema,
     `<firstname>_<lastname>_pg_consumer_packaged_goods`.
   - Rename the database in the `CREATE DATABASE` statement to your **landing database**:
     your **Snowflake Dev Database** with `_DEV` replaced by `_LANDING`. For example, if your
     Dev database is `LAB_DB_ACME_AB12CD34_JDOE_DEV`, create `LAB_DB_ACME_AB12CD34_JDOE_LANDING`.

   > **Why this name?** Unless `source_database` or `DBT_LANDING_DATABASE` is set
   > (as in Team Mode when teammates target a shared landing database), the dbt project
   > finds its sources in the database whose name matches your target and swaps `_DEV` or `_PROD` for `_LANDING`.
   > Using that name means the project finds your sources automatically.

   > **Three identifiers — do not mix them up:**
   > - `WAREHOUSE = '<group_id>'` inside `REST_CONFIG`: your Polaris catalog warehouse ID — **keep as generated** (do not replace with your Snowflake compute warehouse `LAB_WH_...`).
   > - `CATALOG = 'fivetran_catalog_<group_id>'`: your catalog integration name — **keep as generated**.
   > - `CREATE DATABASE CATALOG_DB_<group_id>`: replace `CATALOG_DB_<group_id>` with your `_LANDING` database.

   > **Make both edits before running.** Running the unedited statement leaves `{fivetran_delivered_schema_name}` unresolved and creates `CATALOG_DB_<group>`. If you ran it before editing, run
   > `DROP DATABASE CATALOG_DB_<group>;`, apply both edits, and run the statements again.
   >
   > **Do not click Fix on errors.** If Snowflake's error panel offers a **Fix** button
   > (the AI assistant), don't use it or accept AI suggestions on this statement — it can
   > rewrite the SQL and alter your client secret.

   The statement looks like this (Fivetran's generated SQL includes comments and sets
   `REFRESH_INTERVAL_SECONDS = 1800`; leave that value as generated — tables still appear
   within about a minute). **Do not paste this example; it will not work.**

   ```sql
   CREATE OR REPLACE CATALOG INTEGRATION fivetran_catalog_mystify_velvet
     CATALOG_SOURCE = POLARIS
     TABLE_FORMAT = ICEBERG
     CATALOG_NAMESPACE = 'jane_doe_pg_consumer_packaged_goods'
     REST_CONFIG = (
       ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS,
       CATALOG_URI = 'https://<your-catalog-host>/api/catalog'
       WAREHOUSE = 'mystify_velvet'
     )
     REST_AUTHENTICATION = (
       TYPE = OAUTH
       OAUTH_TOKEN_URI = 'https://<your-catalog-host>/api/catalog/v1/oauth/tokens'
       OAUTH_CLIENT_ID = 'redacted'
       OAUTH_CLIENT_SECRET = 'redacted'
       OAUTH_ALLOWED_SCOPES = ('PRINCIPAL_ROLE:ALL')
     )
     ENABLED = TRUE,
     REFRESH_INTERVAL_SECONDS = 1800;

   CREATE DATABASE LAB_DB_ACME_AB12CD34_JDOE_LANDING
     LINKED_CATALOG = (
       CATALOG = 'fivetran_catalog_mystify_velvet'
     );
   ```

3. Run both statements.
4. Check that Snowflake found your tables:

   ```sql
   SHOW ICEBERG TABLES IN DATABASE <your landing database>;
   ```

5. Once your tables are listed, delete the `CREATE CATALOG INTEGRATION` statement from
   your SQL file (or replace the `OAUTH_CLIENT_SECRET` value with a placeholder) so the
   client secret is not left saved in clear text in **Workspaces**.

**Checkpoint:** Your Consumer Packaged Goods tables, including `cpg_records`, are listed. Keep the
catalog integration: Lake Compute needs it in Part 9.

---

## Part 5: Create your Lake Compute token

Lake Compute runs your dbt models next to your data lake and writes the results back to it
as Iceberg tables. dbt authenticates to it with a compute token that belongs to you.

1. In Fivetran, open **Destinations** and click your destination.
2. Open the **Compute** tab. Check that **Enable Lake Compute** is on; turn it on if it isn't.
3. Under **Compute Token**, click **+ Generate Token** (or **Add new compute token** if you
   have none yet).
4. In **Generate new compute token**:
   - **Token name:** `<firstname>_<lastname>_dbt_platform`
   - Keep **User-scoped token** selected. It is tied to your user and stops working if your
     access to this destination is removed, for example when the lab is cleaned up.
   - **Expiration:** the default is **Does not expire**. Change it to **30 days** (the
     shortest available option).
5. Click **Generate**, then copy the token right away. You'll paste it into
   `DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN` in dbt Platform in Part 7 (after copying your
   Snowflake private key in Part 6), so store it temporarily in a password manager entry
   or private note until then. Don't paste it into a file in your repository, a chat or a
   shared document.

**Checkpoint:** Your token appears in the **Compute Token** list, and you have copied it.

---

## Part 6: Set up dbt Platform

### 6.1 Your development credentials

1. In dbt Platform, open **Studio**. If it asks you to set up credentials, follow the link;
   otherwise open **Your profile → Credentials** and select your project.
2. Set the **Development credentials**:
   - **Auth method:** **Key pair**
   - **Username:** your **Snowflake User**
   - **Private key:** your **Snowflake Private Key**, pasted in full, including the
     `BEGIN` and `END` lines. Leave the passphrase blank.
   - **Database:** your **Snowflake Dev Database**
   - **Schema:** `dbt_<firstname>_<lastname>`
   - Leave **Role** and **Warehouse** blank (they are optional and inherit the
     connection's defaults).
3. Click **Save**. Skip **Test connection** for now — it fails with
   `environment variable 'DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN' not found` until you add
   that variable in Part 7. You will verify the connection by building a staging model in
   Part 8.

   > **Use the key pair, not your password.** Your environment tells dbt to sign in to
   > Snowflake with your key, because Lake Compute writes its results back to Snowflake as
   > you. A password credential fails as soon as a Lake Compute model runs.

### 6.2 Look at what was set up for you

Your project already has what Lake Compute needs, apart from your token. Look, but don't change it:

1. Open **Orchestration → Environments**. There are two: **Development**, used by Studio, and
   **Production**, used by deployment jobs. Production runs from the `lab-work` branch.
2. Open each one. The **dbt version** is **v2 Stable**: Lake Compute only runs on dbt v2
   (Fusion). If either shows a v1 release track, ask your instructor; don't change it yourself.
3. Each environment's **Extended attributes** add Lake Compute as a second adapter. In
   **Development**, open the environment's **Settings** page to see them (they also
   include `database: <your Snowflake Dev Database>`). In **Production**, click the
   profile name under **Connection profiles** to open the **Profile details** panel
   (Production uses `method: self_signed_jwt` on the first line):

   ```yaml
   method: keypair
   lakecompute:
     method: fivetran
     fivetran_credential: "{{ env_var('DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN') }}"
   ```

   - `method: keypair` is the key-pair sign-in to Snowflake that 6.1 set up (Production
     uses `method: self_signed_jwt` for deployment jobs).
   - `lakecompute` is the second adapter. It has no database or schema of its own: it
     writes to the same database and schema as Snowflake.
   - The token is only a reference to an environment variable. Extended attributes are
     visible to anyone who can open the environment, so a token never goes in here.

4. Open the **Environment variables** tab. `DBT_ALLOW_EXPERIMENTAL_ADAPTERS` and
   `DBT_ENGINE_EXPERIMENTAL_MULTI_ADAPTER` are set to `true`: they turn on Lake Compute,
   which is an experimental adapter in dbt.

---

## Part 7: Add your Lake Compute token

dbt reads your token from the secret environment variable `DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN`.
Any variable whose name starts with `DBT_ENV_SECRET_` is masked in logs and in the UI.

1. In **Orchestration → Environments → Environment variables**, click **Add variable**.
2. **Name:** `DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN` (the input box is narrow, so double-check
   the full spelling).
3. Paste your token from Part 5 into both the **Development** and **Production** columns
   (each attendee has their own dbt project, so the Development value is yours alone).
   Leave **Project default** empty, click **Save**, then click **Continue** on the "Your
   changes will impact all users" dialog.
4. Return to Studio and restart the IDE so it picks up the variable: click **⋯** at the
   bottom right, select **Restart Studio**, and confirm **Restart**.

   > Studio's bottom status bar may continue to show **Disconnected** even after
   > restarting; your Snowflake and Lake Compute commands still run normally.
   >
   > Paste the token only into these two fields. Never put it in a model, a YAML file, a
   > commit or a prompt.

---

## Part 8: Configure the project and stage the data on Snowflake

In this lab, each adapter does what it is best at:

| Layer | Runs on | Materialized as |
|---|---|---|
| Staging models | Snowflake, the default adapter | Iceberg tables |
| Fact and summary marts | Lake Compute (`adapter='lakecompute'`) | Iceberg tables |

Lake Compute reads and writes Iceberg tables only, so the staging layer it builds on must be
Iceberg, not views. Snowflake writes its Iceberg tables to the lab's storage, which is
already set up on your Dev and Prod databases.

1. In Studio, select the **`lab-work`** branch (**Change branch → `lab-work`**) and work on
   it for the rest of the lab.
   - If **Change branch** is hidden because **Version control** shows an uncommitted
     change to `.gitignore` (dbt adds `dbt_internal_packages/` after restarting), revert
     `.gitignore` first so **Change branch** reappears.
2. Open `dbt_project.yml`. Under `vars`, set `source_schema` to your connector's schema,
   `<firstname>_<lastname>_pg_consumer_packaged_goods`, and add `review_threshold: 0.1`, which your marts
   will use. Leave `source_database` commented out: the project finds your landing database
   from Part 4 by itself.
3. Under `models: consumer_packaged_goods_lab:`, change `staging` to `+materialized: table`, add
   `+table_format: iceberg`, keep `+schema: staging`, and add `marts` with
   `+materialized: table` and `+adapter: lakecompute`.

The result should look like this, with your schema in place of the placeholder:

```yaml
name: 'consumer_packaged_goods_lab'
version: '1.0.0'
config-version: 2
profile: 'default'

model-paths: ['models']
test-paths: ['tests']
macro-paths: ['macros']

vars:
  source_schema: '<firstname>_<lastname>_pg_consumer_packaged_goods'
  review_threshold: 0.1

models:
  consumer_packaged_goods_lab:
    staging:
      +materialized: table
      +table_format: iceberg
      +schema: staging
    marts:
      +materialized: table
      +adapter: lakecompute
```

4. Open the **Commands** tab in the bottom panel (Studio opens on the **dbt Wizard** tab
   by default, which hides the command bar) and build the staging models this exercise
   uses:

   ```bash
   dbt build --select stg_consumer_packaged_goods__cpg_records
   ```

   Expect one warning (`[UnusedResourceConfigPath (dbt1097)]`) about
   `models.consumer_packaged_goods_lab.marts` on the **Problems** tab until you create the marts in
   Part 10.

5. The build must finish successfully. A zero-row build is not evidence of a populated
   pipeline: if a model is empty, check the Fivetran sync status from Part 3.

**Checkpoint:** `stg_consumer_packaged_goods__cpg_records` is an Iceberg table in your Dev database,
in the schema `dbt_<firstname>_<lastname>_staging`.

---

## Part 9: Check the connection

1. On the **Commands** tab in Studio, run:

   ```bash
   dbt debug
   ```

2. Open the command's **System logs** and read the checks. All of these must be **OK**:
   - **snowflake connection test**
   - **lakecompute connection test**
   - **MDLS write test** and **MDLS read-back test**: Lake Compute can write to your lake
   - **Snowflake propagation test**: what Lake Compute writes becomes visible in Snowflake,
     through the catalog integration you created in Part 4
   - **PAT mint test** (followed by PAT hygiene lines, including `This user has N of 15
     total PATs`)

   The log shows `Running Fusion version` (confirming dbt v2) and **All checks passed!**
   (Snowflake account-casing warnings may print after it; those warnings are harmless.)

**Checkpoint:** `dbt debug` passes every check on dbt v2.

---

## Part 10: Build the marts on Lake Compute

**Business question:** Stockout review. Records are order/product observations, not distinct products. The mean is unweighted.

Use these files:

| File | Purpose |
|---|---|
| `models/marts/fct_consumer_packaged_goods_observations.sql` | Row-level fact table, built on Lake Compute |
| `models/marts/mart_consumer_packaged_goods_review_summary.sql` | Business-facing mart table, built on Lake Compute |
| `models/marts/_consumer_packaged_goods__addon_models.yml` | Model descriptions and generic data tests |
| `tests/assert_consumer_packaged_goods_addon.sql` | Singular reconciliation test; returns rows only when an invariant fails |

**Model requirements**

- Build `fct_consumer_packaged_goods_observations` at one row per `cpg_records.record_id`. Use `ref('stg_consumer_packaged_goods__cpg_records')` and select the source key as `observation_id`.
- Derive `group_key` from `product_category`: use `missing:` for null and `value:` plus its string value otherwise. Keep `group_name` as the display string, using `Unknown` for null. Distinguish a real value named Unknown from a missing value through the key.
- Calculate `metric_value` from `stockout_rate` using safe numeric conversion. This measures the record-level stockout rate on a 0–1 scale.
- Preserve `synced_at`. Set `requires_review` to `metric_value >= review_threshold`, initially 0.1. Missing metrics and their flags stay null; never silently turn them into zero or false.
- Build `mart_consumer_packaged_goods_review_summary` from the fact at one row per `group_key`. Include group name, total observations, measured observations, missing metric count, review count, unweighted mean metric and review share. Divide review count by measured observations with a zero-safe denominator and decimal arithmetic.
- Test unique/non-null observation IDs and group keys, observation-to-staging key relationships and non-null counts. Add a singular test for source/fact row preservation, summary row-count reconciliation, measured + missing = total and review count no greater than measured count. Legitimately missing metrics must remain visible, not fail a blanket non-null test.
- Use these exact output column names on `mart_consumer_packaged_goods_review_summary`, because the aggregate checks later in this worksheet query them: `observation_count`, `measured_count`, `missing_metric_count`, `review_count`.

1. Inspect `models/staging/stg_consumer_packaged_goods__cpg_records.sql` to check its exact column names. (`models/marts` and
   `tests` already exist.) To create each file in Studio, click the new-file icon, then
   click **Save** and enter the full relative path (for example `models/marts/fct_consumer_packaged_goods_observations.sql`). Write the
   fact SQL first: start with the staging input(s), give the output columns explicit names
   and implement the model requirements above. Use CTEs to separate normalization, joins or
   ranking from derived business flags.
2. Start each mart with `{{ config(adapter='lakecompute', materialized='table') }}`. This one
   line moves the model from Snowflake to Lake Compute. Use `ref()` for staging dependencies;
   never hard-code your schema in SQL.
3. Write the marts in **DuckDB SQL**, the dialect Lake Compute speaks. Use
   `try_cast(x as double)` for safe numeric conversion and `try_cast(x as date)` or
   `try_strptime(...)` for dates. Numeric source columns can arrive as text, so convert them
   before doing arithmetic or comparisons.
4. Write the second mart from `ref()` of your fact. Keep its documented grain. Review null
   handling and arithmetic before moving on.
5. Create the YAML file with `version: 2`, a `models` list, descriptions, column
   definitions and `data_tests`. Add `unique`/`not_null` only where the contract requires
   them. For relationships, use `arguments: {to: ref('model_name'), field: key_column}`
   with the actual model and field. Do not duplicate the existing staging model declarations.
6. Write the singular test as one or more SELECTs joined with `union all`. Each SELECT
   returns a failure label only when an invariant is violated. A passing singular test
   returns zero rows.
7. Open **Lineage**, change the selector to `+mart_consumer_packaged_goods_review_summary` (the default `2+...+2`
   stops before the source) and click **Update Graph** to follow the chain from the
   source through the Snowflake staging models to the two Lake Compute marts.

Try your own implementation before comparing it with the **Full answer** at the end.

> **How the two adapters share data.** Your staging models are Iceberg tables that Snowflake
> wrote to the lake. Lake Compute reads them there, runs your mart SQL next to the data and
> writes each mart back as an Iceberg table. The catalog integration from Part 4 then makes
> each mart visible in Snowflake, in the same database and schema a Snowflake model would
> use. Lake Compute supports `table`, `incremental` and `ephemeral` models and data tests;
> it does not support views, pre- or post-hooks, grants or unit tests.

---

## Part 11: Build and validate

1. Inspect the resolved targets before building:

   ```bash
   dbt ls --select +mart_consumer_packaged_goods_review_summary --resource-type model --output json --output-keys name database schema alias
   ```

   Every model should target your **Snowflake Dev Database**. The staging models use
   `dbt_<firstname>_<lastname>_staging` and the two marts use `dbt_<firstname>_<lastname>`.

2. Build the mart, its ancestors and their tests:

   ```bash
   dbt build --select +mart_consumer_packaged_goods_review_summary
   ```

3. Require a successful final result. Read failing test output and repair the model or
   assumptions; don't remove tests just to get a green run. Check the singular
   reconciliation test ran. If it didn't, run it explicitly:

   ```bash
   dbt test --select assert_consumer_packaged_goods_addon
   ```

4. Run an aggregate check through dbt and record the result:

   ```bash
   dbt show --inline "select coalesce(sum(observation_count), 0) as observations, coalesce(sum(measured_count), 0) as measured, coalesce(sum(missing_metric_count), 0) as missing, coalesce(sum(review_count), 0) as flagged from {{ ref('mart_consumer_packaged_goods_review_summary') }}" --limit 1
   ```

   Don't expect fixed numbers: each lab's sync state can differ.

5. Commit your work: click **Commit and sync**, enter a message such as
   `Add consumer_packaged_goods marts on Lake Compute` and confirm. This pushes `dbt_project.yml`, the two
   marts, the YAML file and the test to `lab-work`, the branch your Production job runs
   (`.gitignore` may also be included as a sixth file because dbt adds
   `dbt_internal_packages/` to it).

**Checkpoint:** The marts and their tests pass on Lake Compute, you have your aggregate
result, and your work is on `lab-work`.

---

## Part 12: Run the build from a Production job

Your **Production** environment runs the `lab-work` branch with its own credentials and
writes to your **Snowflake Prod Database**, in the schema `DBT_PROD`.

1. Open **Orchestration → Jobs** and click **Create job → Deploy job**.
2. **Job name:** `consumer_packaged_goods_build_<firstname>_<lastname>`. **Environment:** **Production**.
3. Under **Commands**, replace the default `dbt build` with:

   ```bash
   dbt build --select +mart_consumer_packaged_goods_review_summary
   ```

4. Turn off every trigger: no schedule, no job-completion trigger. **Save**.
   - *(Note: Deploy jobs do not accept `dbt show`, so you will verify the Production
     aggregate in Snowflake in Part 13.)*
5. Click **Run now** and wait for the result.
6. Open the run. Check that it checked out `lab-work` at your latest commit, that the log
   shows `Running Fusion version`, and that the staging models and both marts built into
   `DBT_PROD` (plus `DBT_PROD_STAGING` for staging) and all tests passed.
   - The `dbt build` step may show an orange **Warning** badge due to a harmless Snowflake
     account-casing warning — verify that every model and test passed.
   - The run page does not indicate which adapter built each model; you'll confirm that in
     Snowflake in Part 13.

**Checkpoint:** The Production job built the same models and passed all tests on Snowflake
and Lake Compute in `DBT_PROD`.

---

## Part 13: Query your models from Snowflake

Every model you built is a table in Snowflake, whichever adapter built it.

1. In your Snowflake SQL file, look at the staging table Snowflake built:

   ```sql
   SHOW ICEBERG TABLES IN SCHEMA <your Dev database>.DBT_<FIRSTNAME>_<LASTNAME>_STAGING;
   ```

2. Query the mart Lake Compute built:

   ```sql
   SELECT * FROM <your Dev database>.DBT_<FIRSTNAME>_<LASTNAME>.MART_CONSUMER_PACKAGED_GOODS_REVIEW_SUMMARY LIMIT 10;
   ```

3. Repeat the aggregate check, against the Production job's output:

   ```sql
   select coalesce(sum(observation_count), 0) as observations, coalesce(sum(measured_count), 0) as measured, coalesce(sum(missing_metric_count), 0) as missing, coalesce(sum(review_count), 0) as flagged from <your Prod database>.DBT_PROD.MART_CONSUMER_PACKAGED_GOODS_REVIEW_SUMMARY;
   ```

   The result should match the aggregate you recorded from Studio in Part 11. (If they
   differ, check whether a Fivetran sync ran in between or whether your latest commit was
   pushed to `lab-work`.)

   > **Tip:** Run `SHOW ICEBERG TABLES IN DATABASE <your Prod database>;` (or Dev) to see
   > which adapter built each table — staging tables show catalog `SNOWFLAKE` (`MANAGED`),
   > while the two marts show your `FIVETRAN_CATALOG_...` integration (`UNMANAGED`).

**Checkpoint:** Snowflake reads the staging tables it built and the marts Lake Compute
built, in Dev and in Prod.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **AWS Read and Write Access** test fails | You opened someone else's destination, or the bucket, prefix or role ARN was mistyped | Check that the destination name matches your **Fivetran Destination** field and the values match your 1Password link, then re-run the test; if it still fails, ask the instructor to confirm your destination was given access to your role |
| `SHOW ICEBERG TABLES` returns nothing | The initial sync hasn't finished, or the statement came from someone else's destination | Check the sync is complete (Part 3) and that you copied the statement from the destination in your **Fivetran Destination** field, wait about a minute, then run it again |
| A source table is not found in dbt | The landing database is not named after your Dev database, or `source_schema` is wrong | Name it like your Dev database with `_DEV` replaced by `_LANDING` (Part 4), and set `source_schema` to `<firstname>_<lastname>_pg_consumer_packaged_goods` |
| **Test connection** fails with `environment variable 'DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN' not found` | The token variable isn't created until Part 7 | Click **Save** without testing (Part 6.1), add the variable in Part 7, and verify your connection by building a staging model in Part 8 |
| **Change branch** is hidden in Studio | Studio has an uncommitted `.gitignore` edit (`dbt_internal_packages/`) | Revert `.gitignore` in **Version control**, then select **Change branch → `lab-work`** (Part 8) |
| `dbt debug` fails with `AuthenticationFailed (dbt1011)` (`unsupported authentication method self_signed_jwt`) | Your Development environment still has `method: self_signed_jwt` (a lab launched before the fix) | Ask your instructor to switch Development's extended attributes to `method: keypair`, then restart Studio (**⋯ → Restart Studio**) |
| `dbt debug` fails the lakecompute connection test | The token variable is missing or wrong in Development | Check the **Development** value of `DBT_ENV_SECRET_LAKE_COMPUTE_TOKEN` in **Orchestration → Environments → Environment variables** (Part 7), then restart Studio (**⋯ → Restart Studio**); generate a new token if needed |
| The Production job fails to reach Lake Compute | The token has no **Production** value | Set it in the Production column (Part 7) |
| `dbt debug` fails a write test with `Schema ... does not exist` | Nothing has been built in your schema yet | Build the staging models (Part 8), then run `dbt debug` again |
| `dbt debug` fails the Snowflake propagation test | The catalog integration from Part 4 is missing or its secret was regenerated | Recreate it from the current statement in **Catalog integration → Snowflake** |
| Snowflake sign-in fails with a key-pair error | The private key was pasted incompletely, or the credential uses a password | Paste the whole **Snowflake Private Key**, including the `BEGIN` and `END` lines, with **Key pair** selected |
| dbt ignores `adapter='lakecompute'`, or the log shows a 1.x version | The environment runs a dbt v1 release track | Ask your instructor: Lake Compute needs **v2 Stable** |
| `501: Views are not supported on Lake Compute` | A Lake Compute model, or a model it reads, is a view | Make the staging layer an Iceberg table (Part 8) and the marts tables |
| `dbt1159` `Deprecated test arguments ... at top-level` when dbt parses the project | A generic test's parameters (`to`, `field`) sit directly under the test name, the dbt 1.x layout | Nest them under `arguments:`, as in `relationships: {arguments: {to: ref('model_name'), field: key_column}}`, then build again |
| Conversion or comparison errors in a mart | A numeric source column arrived as text | Convert it with `try_cast(... as double)` before using it |

---

## What you did

You configured a Managed Data Lake Service destination on Amazon S3 with Lake Compute
turned on, synced the Consumer Packaged Goods data into it as Apache Iceberg and connected Snowflake to
it through a catalog-linked database. In dbt Platform, one project used two adapters:
Snowflake staged the data as Iceberg tables, and Fivetran Lake Compute built two tested
marts next to the lake. You ran the same build from a Production job, and read every layer
from Snowflake.

## References

- Lake Compute — `docs.getdbt.com/docs/lake-compute`
- Managed Data Lake Service — `fivetran.com/docs/managed-data-lake-service`
- Query Iceberg tables from Snowflake — `fivetran.com/docs/managed-data-lake-service/tutorials`
- [Lake Compute on a workstation, the same exercise without a warehouse](../../../workstation/manual/consumer_packaged_goods/lake_compute_workstation_hands_on_lab.md)

## Full answer

Compare this implementation with yours after attempting the exercise. The complete
`dbt_project.yml` is in Part 8. Existing staging and source files stay in place. Different
SQL can be correct if it meets the same grain, null-handling and reconciliation contracts.

### `models/marts/fct_consumer_packaged_goods_observations.sql`

```sql
{{ config(adapter='lakecompute', materialized='table') }}
with normalized as (
    select
        record_id as observation_id,
        case when product_category is null then 'missing:'
             else concat('value:', cast(product_category as varchar)) end as group_key,
        coalesce(cast(product_category as varchar), 'Unknown') as group_name,
        try_cast(cast(stockout_rate as varchar) as double) as metric_value,
        synced_at
    from {{ ref('stg_consumer_packaged_goods__cpg_records') }}
)
select *, metric_value >= {{ var('review_threshold', 0.1) }} as requires_review
from normalized
```

### `models/marts/mart_consumer_packaged_goods_review_summary.sql`

```sql
{{ config(adapter='lakecompute', materialized='table') }}
select
    group_key,
    min(group_name) as group_name,
    count(*) as observation_count,
    count(metric_value) as measured_count,
    sum(case when metric_value is null then 1 else 0 end) as missing_metric_count,
    sum(case when requires_review then 1 else 0 end) as review_count,
    avg(metric_value) as mean_metric_value,
    1.0 * sum(case when requires_review then 1 else 0 end)
        / nullif(count(metric_value), 0) as review_share
from {{ ref('fct_consumer_packaged_goods_observations') }}
group by group_key
```

### `models/marts/_consumer_packaged_goods__addon_models.yml`

```yaml
version: 2
models:
  - name: fct_consumer_packaged_goods_observations
    description: "One row per cpg_records.record_id. Metric: record-level stockout rate on a 0\u20131 scale. Missing metrics and unknown review flags are retained."
    columns:
      - name: observation_id
        data_tests:
          - unique
          - not_null
          - relationships:
              arguments:
                to: ref('stg_consumer_packaged_goods__cpg_records')
                field: record_id
      - name: group_key
        data_tests:
          - not_null
  - name: mart_consumer_packaged_goods_review_summary
    description: "One row per group_key derived from product_category. Counts are observations; review_share excludes missing metrics."
    columns:
      - name: group_key
        data_tests:
          - unique
          - not_null
      - name: observation_count
        data_tests:
          - not_null
      - name: measured_count
        data_tests:
          - not_null
      - name: missing_metric_count
        data_tests:
          - not_null
      - name: review_count
        data_tests:
          - not_null
```

### `tests/assert_consumer_packaged_goods_addon.sql`

```sql
-- Fail if rows disappear, multiply, or are counted incorrectly in the summary.
select 'source_grain' as failure
where (select count(*) from {{ ref('fct_consumer_packaged_goods_observations') }}) <>
      (select count(*) from {{ ref('stg_consumer_packaged_goods__cpg_records') }})
union all
select 'summary_reconciliation' as failure
where (select count(*) from {{ ref('fct_consumer_packaged_goods_observations') }}) <>
      (select coalesce(sum(observation_count), 0) from {{ ref('mart_consumer_packaged_goods_review_summary') }})
union all
select 'metric_reconciliation' as failure
from {{ ref('mart_consumer_packaged_goods_review_summary') }}
where measured_count + missing_metric_count <> observation_count
   or review_count > measured_count
   or review_count < 0
```
