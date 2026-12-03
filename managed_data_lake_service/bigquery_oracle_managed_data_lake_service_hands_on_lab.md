# Hands-on Lab: Managed Data Lake Service (BigQuery, Oracle)

*Updated October 2026. Reviewed against the Fivetran Managed Data Lake Service setup
and metadata catalog documentation. End-to-end validation with provisioned lab
resources is still required before delivery.*

Thank you for registering for our hands-on lab. This worksheet provides all the
information you need to prepare. Please read through the requirements first. If you can't
meet them, let us know and we'll rebook you for another workshop.

> **Completing this lab self-paced?** Use your own Fivetran account, Google Cloud project, GCS bucket, Oracle source, and BigQuery access. Skip Housekeeping and Parts 0–1, and follow the [GCS setup guide](https://fivetran.com/docs/managed-data-lake-service/setup-guide) to grant the storage and BigQuery permissions described below. Replace the supplied names and credentials with your own, use your bucket’s actual region, and perform the instructor demo yourself. Other MDLS-supported clouds and query engines require different setup instructions.

---

## Objective

Stand up a Managed Data Lake Service destination on Google Cloud Storage, sync the
Oracle `<industry>` tables into it as Apache Iceberg, and observe an instructor-led
BigQuery query of one of them, `<table_name>`. BigLake Metastore (classic) registers the tables
as BigQuery external Iceberg tables; the underlying data stays in GCS.

The source schema is your lab's industry, referred to in this worksheet as `<industry>`. It is
`agriculture` by default; your instructor will tell you if your lab uses a different one (for
example `retail`). `<table_name>` is any table in your `<industry>` schema (for Agriculture,
`coffee_prices`).

## Requirements

- Web browser (Chrome)
- No local software installation is required.
   - Attendees work in the Fivetran web UI. The instructor uses the Google Cloud console
     and BigQuery Studio for provisioning and demonstrations.
- Attendees do not need or receive BigQuery Studio access.

## Housekeeping

- You will receive an invitation to the **MDLS_HANDS_ON_LAB** Fivetran account.
- **Do not set up a new account or trial** — you will receive an invite to a dedicated
  Fivetran account prior to the lab.
- Confirm that you have received the invite. It is sent to the email address you used
  to sign up for this lab and originates from `notifications@fivetran.com`.

## What you'll do in this lab

1. Set up a Managed Data Lake destination on Google Cloud Storage
2. Set up a connector to send data to the data lake
3. Observe the instructor query the landed Iceberg data from BigQuery

---

## Part 0: Credentials

### Google Cloud lab details

Provided by your instructor via a 1Password link:

- **Bucket name**: the provisioned GCS bucket.
- **Bucket Region**: `us-east4` for the instructor-led lab.
- **BigQuery Project ID**: the project in which Fivetran registers external tables.
- **BigQuery Dataset Prefix**: the lab-specific prefix, including its trailing underscore
  (for example, `bqp001_`). Add your participant name as instructed in Part 3.

Use lowercase letters, digits, and underscores for name components. Use the same
`<firstname>_<lastname>` throughout the worksheet (for example, `jane_doe`). If two
participants have the same name, the instructor assigns a unique suffix, such as
`jane_doe_2`, to use everywhere that participant name appears.

### Oracle

- Connection credentials are provided by your instructor via a 1Password link.

### Instructor prerequisites

- Provision the Oracle source with the lab's industry tables (Agriculture by default, including
  `coffee_prices`), and a database user with the permissions required for Teleport Sync.
  See the [Oracle setup guide](https://fivetran.com/docs/connectors/databases/oracle/oracle-connector/setup-guide).

- Provision the GCS bucket in `us-east4` and the Google Cloud project for table registration.
- Each attendee's destination is created at launch, and its **Fivetran service account**
  is granted **Storage Object Admin** on the lab bucket and the required BigQuery
  permissions in the registration project before attendees open it. The [GCS setup guide](https://fivetran.com/docs/managed-data-lake-service/setup-guide)
  documents **BigQuery Data Editor** or a custom role with the required permissions.
  Any dataset-prefix restrictions must cover the names used in this lab and Fivetran's
  automatically created metadata datasets.
- Ensure the instructor's own Google Cloud identity can inspect the bucket, view the
  registered tables, and run BigQuery queries against their underlying GCS data.
  Validate this access before delivery; granting the Fivetran service account access
  does not grant the instructor access.
- Attendees use the Fivetran-managed service account of the destination created for them;
  they do not paste a BigQuery service-account JSON key into this setup.

### Fivetran destination

- **Fivetran Destination**: the name of the destination created for you when the lab
  was launched. It starts with `lbs_mdls_`. You open it in Part 2, and it is the only
  destination you set up in this lab.

---

## Part 1: Accessing the provided resources

1. Accept your Fivetran invitation and log in at [the Fivetran login page](https://fivetran.com/login).
   - If you are new to Fivetran, open the invitation email from `notifications@fivetran.com`,
     click **Accept Invite** and set a password. **Do not sign up for a new account or trial.**
   - The set-password page appears only the first time you open the invite link. If you open
     it again and land on the login screen without having set a password, click **Forgot your
     password?** to set one.
   - If you already have a Fivetran account, sign in with those credentials.
2. If you belong to more than one Fivetran account, switch to `MDLS_HANDS_ON_LAB` via the
   drop-down menu in the top left. New users land directly in the lab account (with no
   account drop-down).

**Checkpoint:** You are signed in to the `MDLS_HANDS_ON_LAB` Fivetran account.

---

## Part 2: Setting up the data lake destination

We'll begin by setting up a Managed Data Lake destination.

1. Navigate to the **Destinations** tab in the left-hand navigation.
2. Find the destination named in the **Fivetran Destination** field of your 1Password
   link (it starts with `lbs_mdls_`). It was created for you when the lab was launched
   and shows as **Incomplete** until you finish setting it up. Click it.

   > **Make sure it's yours.** Your destination is the only one that has been given
   > access to the lab bucket and the registration project; anyone else's will fail its
   > setup tests.

3. Three Fivetran Managed Data Lake Service options appear. Select the
   **Google Cloud Storage** option by clicking its **Set up** button.
4. For **Bucket**, enter the bucket name provided via the 1Password credentials link.
5. For the **GCS Prefix Path**, enter `<firstname>_<lastname>_oracle_mdls`, again replacing the
   placeholders with your name.

   > **Note — this field is immutable.** The prefix path cannot be changed after the
   > destination is created. The same is true of the bucket and the region. Getting it
   > wrong means recreating the destination, so check your spelling now.

6. For the **Bucket Region**, choose **us-east4**, matching the provisioned bucket.

7. Enable **Update BigLake Metastore** and enter the **BigQuery Project ID** from
   your credentials in the **Google Cloud Project ID** field.

   > **Note — catalog integrations are final.** Catalog integration settings cannot be
   > edited after the first successful sync into the data lake. In a real engagement you
   > would decide these *before* creating the destination, based on which engines the
   > customer will use. For this lab, keep BigLake enabled so Fivetran registers the
   > tables as BigQuery external Iceberg tables for the instructor's query demo.

8. Set **Write Delta Format** to **ON** for demonstration purposes. Iceberg is the
   default format; Delta metadata is optional and must be explicitly enabled.
   This toggle adds a Delta transaction log alongside the Iceberg metadata over the
   same Parquet files. BigQuery continues to query **Iceberg** in this lab.
   Set **Snapshot Retention Period** to one week and leave the remaining options
   at their defaults.

9. Click **Save & Test**.

   > If the GCS or BigLake access test fails, check that you opened your own destination
   > and that the bucket and project ID match your credentials, then confirm with your
   > instructor that your destination was given access.

10. Let the setup tests run. For GCS these are **Input Validation** and **GCS Read and
    Write Access**. A **BigLake Metastore Access** test also runs since we enabled it.

11. Once the tests complete successfully, click **View Destination**.

**Checkpoint:** All setup tests show green, and your destination appears in the
Destinations list under the name in your **Fivetran Destination** field. Every Managed
Data Lake destination is provisioned
with the **Fivetran Catalog** automatically. The additional BigLake integration
registers external Iceberg tables in BigQuery for the instructor demo in Part 4.

---

## Part 3: Creating a connector

Now we'll create a connector to sync data into our managed data lake in GCS.

1. Navigate to the **Connections** tab. (You can ignore the paused
   `fivetran_metadata_<group>` connection already listed — that is the automatic Fivetran
   Platform connector.)
2. Click **Add Connection**.
3. Search for **Oracle**, hover over it and click **Set up**.
4. If prompted to choose a destination, select the one from Part 2 (matching your
   **Fivetran Destination** field); if you only have access to one destination, Fivetran
   preselects it automatically.
5. Select **Fivetran naming**. The name you provide in the **Destination schema prefix** field becomes the name of
   your connector. Use `<dataset_prefix><firstname>_<lastname>_oracle`, where
   `<dataset_prefix>` is the **BigQuery Dataset Prefix**, including its trailing underscore.
   For example, `bqp001_` and `jane_doe` produce `bqp001_jane_doe_oracle`. Each participant
   must use their own name so their tables register in a separate BigQuery dataset.

   > Write this value down. You'll need it in Part 4, because Fivetran combines it with
   > the source schema name to form the catalog namespace and BigQuery dataset:
   > `<dataset_prefix><firstname>_<lastname>_oracle_<industry>`, or
   > `bqp001_jane_doe_oracle_agriculture` in this example.

6. Populate the setup form with the provided Oracle credentials. For **Database**,
   use the supplied service name or SID for a non-multitenant database, or the
   pluggable database (PDB) service name for a multitenant database.
7. For **Authentication Method**, select **Connect with username and password**.
8. For **Connection method**, make sure **Connect directly** is selected.
9. For **Update Method**, select **Fivetran Teleport Sync**.
   - *Context:* Fivetran Teleport Sync detects changes by comparing source data
     between syncs. The lab uses a provisioned read-only database connection and
     does not require attendees to configure log-based change capture.
10. Click **Save & Test**.
11. When prompted for the TLS certificate, select the certificate using its radio button, then click **Confirm**.
12. Wait for the setup tests to complete, then click **Continue**.
13. Fivetran now fetches all tables, schemas, and columns for the provided database.
14. The Fivetran database user provided to you via 1Password has access to the `<industry>` schema, which
    includes the `<table_name>` table the instructor will query in Part 4.
15. Select the `<industry>` schema and all of its tables. Oracle may display
    unquoted source identifiers in uppercase (for Agriculture, `AGRICULTURE` and
    `COFFEE_PRICES`); with **Fivetran naming**, use the delivered lowercase names in the
    BigQuery query below.
16. Click **Save & Continue**.
17. For handling schema changes, select **Allow all**.
18. Click **Start Initial Sync** (if a Fivetran promo popover intercepts your first click, dismiss it and click **Start Initial Sync** again).
19. Wait for the sync to complete.

**Checkpoint:** The connection shows a completed initial sync of the `<industry>` schema.
Fivetran has written each table's data to
`gs://<your_provisioned_bucket>/<firstname>_<lastname>_oracle_mdls/<dataset_prefix><firstname>_<lastname>_oracle_<industry>/<table>/`
(for example `.../coffee_prices/`) as Parquet files with Iceberg metadata. Because you
enabled **Write Delta Format** in Part 2, a Delta transaction log is also present.


> **Instructor demo:** If you look at the GCS bucket, you can see the folder structure
> Fivetran created: a `data/` folder holding the shared Parquet files, a `metadata/`
> folder for the Iceberg snapshots and schemas, and a `_delta_log/` folder for the Delta
> transaction log. The Delta metadata is present because we explicitly enabled it
> for this demonstration. Both sets of metadata reference the same Parquet data;
> Iceberg is written by default, while Delta is optional.
>
> Since **BigLake Metastore** was enabled, Fivetran registers external Iceberg tables
> in BigQuery. The instructor verifies registration and query access in Part 4.

---

## Part 4: Instructor demo — Querying the data from BigQuery

**Instructor-led only:** Attendees follow the demonstration; no attendee BigQuery
Studio login is required. Attendees confirm their own completed sync in Fivetran.

1. In BigQuery Studio, select the **BigQuery Project ID** configured in Part 2.
2. In Explorer, locate a participant's dataset:
   `<dataset_prefix><firstname>_<lastname>_oracle_<industry>`
   (for example, `bqp001_jane_doe_oracle_agriculture`). Confirm it belongs to that participant.
3. Open `<table_name>` (for Agriculture, `coffee_prices`) and inspect its external-table details and Iceberg metadata
   location in the participant's GCS path. Explain that BigQuery queries the data
   stored in GCS through the external table registered by Fivetran.
4. Open a SQL query tab. Replace every placeholder below with the selected participant's
   values, keeping the backticks around the fully qualified table name. Set the query
   processing location to match the dataset location (`us-east4` for the provisioned lab).

   ```sql
   SELECT *
   FROM `<project_id>.<dataset_prefix><firstname>_<lastname>_oracle_<industry>.<table_name>`
   LIMIT 10;
   ```

5. Run the query and show the returned rows. For example, the table identifier for
   Jane Doe in an Agriculture lab is `your-project-id.bqp001_jane_doe_oracle_agriculture.coffee_prices`;
   replace `your-project-id` with the actual lab project ID.

**Checkpoint:** The instructor shows rows from the selected participant's
`<table_name>` external Iceberg table. Attendees can connect their Fivetran sync,
participant-specific GCS path, and registered BigQuery dataset to the query result.

If the dataset or table is missing, verify the project ID, participant's schema prefix,
BigLake toggle, completed sync, and Fivetran service-account permissions. If the table
is visible but the query fails, check the instructor's query/data access and the query
processing location before retrying.

---

## What you did

You configured a Managed Data Lake Service destination on Google Cloud Storage and
synced the Oracle `<industry>` tables as Apache Iceberg, with optional Delta
metadata explicitly enabled for the storage demo. You then observed the instructor
query `<table_name>` from a participant-specific BigQuery dataset. BigLake Metastore
(classic) registers these external Iceberg tables while the underlying data remains
in GCS; the default Fivetran Catalog also remains available.

## Further reading

- [Managed Data Lake Service](https://fivetran.com/docs/managed-data-lake-service)
- [Setup guide — see the GCS section](https://fivetran.com/docs/managed-data-lake-service/setup-guide)
- [Metadata catalogs — including BigLake metastore](https://fivetran.com/docs/managed-data-lake-service/metadata-catalogs)
- [Managed Data Lake Service tutorials](https://fivetran.com/docs/managed-data-lake-service/tutorials)
- [Oracle connector setup guide](https://fivetran.com/docs/connectors/databases/oracle/oracle-connector/setup-guide)
