# Hands-on Lab: Technical Foundations

*Updated July 2026. Verified against the current Fivetran Technical Foundations documentation.*

Thank you for registering for our hands-on lab. This worksheet provides everything you need to prepare and to work through the lab. Please read through the requirements first. If you can't meet them, let us know and we'll rebook you for another workshop.

> **Completing this lab self-paced?** This worksheet is written for our instructor-led sessions, which use a provisioned Fivetran account, a PostgreSQL source, and a Snowflake destination with instructor-provided credentials. If you're working through the lab on your own, you don't need any of those: use your own Fivetran partner account and any [Fivetran-supported source](https://fivetran.com/docs/connectors) and [destination](https://fivetran.com/docs/destinations) you have access to. Skip the Housekeeping section and Parts 0–1, and use the remaining parts as an example of what each step looks like, adapting setup details, credentials, and naming to your own resources. If you can't provision your own resources, contact Fivetran to schedule an instructor-led session.

---

## Objective

Set up a **Destination** and a **Connection** in Fivetran, sync source data into Snowflake, deploy a Quickstart transformation, and manage notifications — putting the core Fivetran object model and workflow into practice end to end.

## Requirements

- **Web browser**
  - Chrome or Firefox (latest version recommended)

---

## Housekeeping

**Invitation to the `TECH_FOUNDATIONS_HANDS_ON_LAB` Fivetran account**

- Do **not** set up a new account or trial. You will receive an invite to a dedicated Fivetran account prior to the lab.
- Confirm that you have received the invite to the Fivetran account.
- The invite is sent to the email address you used to sign up for this lab and originates from `notifications@fivetran.com`.

**Snowflake data warehouse**

- Credentials provided by your instructor (see Part 0).

**PostgreSQL database**

- Credentials provided by your instructor (see Part 0).

---

## What you'll do in this lab

1. Create a destination in Fivetran
2. Create and sync a connection
3. Deploy a Quickstart transformation
4. Manage notifications

> User, team, and role management is covered in the Operations Management hands-on lab.

---

## Part 0: Credentials

### Snowflake

- Provided by your instructor via a 1Password link. The Fivetran destination uses **key pair authentication**, so the link includes a private key rather than a password.
   - When you paste these credentials into the destination setup form, make sure you select **SaaS** as the deployment model.

### PostgreSQL

- Provided by your instructor via a 1Password link.

---

## Part 1: Accessing the provided resources

### Access Fivetran (new users)

1. Accept your Fivetran invitation email from `notifications@fivetran.com` (**Accept Invite**) and set a password, then log in at [https://fivetran.com/login](https://fivetran.com/login). **Do not sign up for a new account or trial.**
2. The set-password page appears only the first time you open the invite link — if you open it again and land on the login screen without having set a password, click **Forgot your password?** to set one.
3. As a new user, you'll go through a short new-user onboarding flow. The exact prompts change from time to time — you can **Skip** the "tell us about yourself" style questions, and where you're asked what software you use, pick any option (for example, **Salesforce**) or click **Skip**. These selections are cosmetic and don't affect the lab.
4. When prompted to set up your first connection, click through the welcome prompt (for example, **Let's go**) to reach your dashboard.
5. Close any informational pop-ups (such as pricing or product announcements).

### Access Fivetran (existing users)

1. If you already have a Fivetran account, use your existing Fivetran credentials to log in.
2. If you forgot your password, click the **Forgot your password?** link.
3. If you belong to more than one Fivetran account, switch to the account you've been added to using the account drop-down menu in the top-left of the dashboard. (New users land directly in the lab account with no drop-down.)

---

## Part 2: Creating a destination

1. In Fivetran, navigate to the **Destinations** tab and click **Add destination**.
2. Search for **Snowflake** and select it.
3. Give the destination the name `<firstname>_<lastname>_snowflake`, replacing `<firstname>` and `<lastname>` with your actual first and last names. Click **Add**.
4. Enter the provided Snowflake credentials.
5. For the authentication method, select **Key Pair** and paste in the provided private key.
6. In the **Deployment model** section, select **SaaS**.
7. Click **Load Virtual Warehouses** and select the warehouse provided in your credentials.

   > **Note:** Do not select the `SNOWFLAKE_LEARNING_WH` as it will not work for this lab.

8. For **Table Type**, select **Snowflake Native Tables**.
9. Leave the remaining fields at their default values. Do not make any changes.
10. Click **Save & Test**.
11. Wait for the setup tests to complete. When they pass, you'll see all connection tests marked successful.
12. Click **View Destination** (or **Continue**) to proceed.

> **Note:** Every destination you create automatically includes the free **Fivetran Platform Connection** (schema `fivetran_metadata`), which loads metadata about your account, connections, and usage. You'll use it in Part 4.

---

## Part 3: Creating a connection

> In current Fivetran terminology, a **connector** is the reusable source type (for example, PostgreSQL), and a **connection** is the configured instance you set up from it. You can create many connections from the same connector.

1. Navigate to the **Connections** tab and, in the top-right corner, click **Add connection**.
2. Search for **PostgreSQL**, hover over the connector tile, and click **Set up**.
3. If prompted to choose a destination, select the one you created in Part 2 (make sure you don't use someone else's destination) and click **Select**; if you only have access to one destination, Fivetran preselects it automatically.
4. Step through the five-step PostgreSQL setup wizard (click **Next** or **Save and continue** on each step):
   - **Prerequisites:** review and continue.
   - **Connection name:** select **Fivetran naming** (the default is Source naming; Fivetran naming standardizes schema, table, and column names and is required for Quickstart transformations). Set **Destination schema prefix** (default `postgres`) to `<firstname>_<lastname>_postgres`, replacing `<firstname>` and `<lastname>` with your actual first and last names.
   - **Networking:** leave **Connection Method** at **Connect directly**.
   - **Database access:** enter the provided PostgreSQL credentials. For **Authentication Method**, select **Username and password**.
   - **Incremental sync:** for **Incremental sync method** (default **Logical Replication**), select **Query-Based**. Leave the **Capture Deletes** toggle on (it is enabled by default and cannot be turned off later).
     - *Context:* PostgreSQL's older XMIN and Fivetran Teleport Sync methods have been sunset and replaced by **Query-Based** change data capture. Existing Teleport/XMIN connections keep working.
5. Click **Save & Test**.
6. When prompted, confirm the TLS certificate by selecting the certificate and clicking **Confirm**.
7. Wait for the setup tests to complete. When they pass, you'll see all connection tests marked successful.
8. Click **Continue**.
9. Fivetran now fetches all tables, schemas, and columns for the database.
10. The Fivetran database user provided to you via 1Password has access to your lab's industry schema, referred to below as `<industry>`. It is `agriculture` by default; your instructor will tell you if your lab uses a different one (for example `retail`). Make sure the `<industry>` schema and all of its tables are selected, then click **Save & Continue** to proceed.
11. For handling schema changes, select **Allow all**, then click **Continue** (or **Save**).
12. Click **Start Initial Sync** (if a Fivetran promo popover intercepts your first click, dismiss it and click **Start Initial Sync** again). Wait for the initial (historical) sync to finish, then let at least one **incremental** sync complete. At least one incremental sync must complete for this lab.
13. The sync will finish in about 1–2 minutes. A successful sync shows the connection status as **Active** with the synced tables and row counts.

> **Checkpoint — sync schedule and sync modes:**
> - By default, connections sync on a **fixed interval of every 6 hours**. You can change this on the connection's **Settings** tab (options range from 1 minute up to 24 hours; a **Cron** schedule is also available on Enterprise/Business Critical plans).
> - Fivetran supports two **sync modes**: **Soft delete** (the default — deleted source rows are marked with `_fivetran_deleted = TRUE` rather than removed) and **History mode** (SCD Type 2, which tracks every version of a row using `_fivetran_start`, `_fivetran_end`, and `_fivetran_active`).

---

## Part 4: Creating transformations

Now we'll explore adding **Transformations**. For simplicity, we'll start with **Quickstart transformations** (no-code, pre-built data models that run in your destination).

> If you'd like to go deeper on the dbt Core and dbt Cloud integrations, we recommend our Transformations training and hands-on lab, which focus on those integrations.

1. Navigate to the **Transformations** tab.
2. Quickstart data models can be added for any connection you configure that has a supported pre-built package.
3. Select the **Fivetran Platform Connection** (schema `fivetran_metadata`) associated with your destination and click **Add & Run**.
   - *Note:* The Fivetran Platform Connection was formerly called the Fivetran Log Connector.
4. That's it. The Quickstart package for the Fivetran Platform Connection has been added and will run whenever your `fivetran_metadata` connection finishes syncing.
5. Click into the **Fivetran Platform / `fivetran_metadata`** transformation to explore its **Run log**, **Data Models**, **Schedule**, and **Details**.

> **Note:** Transformations are billed in monthly **model runs** (not MAR), and the first **5,000 model runs per month are free**. They are not supported on the Managed Data Lake Service.

---

## Part 5: Managing notifications

Now we'll learn how to manage **Notifications**. In Fivetran, a notification is an automatically generated email that informs you about important activity, such as connection failures and other errors. Notification settings are unique to your user.

1. Navigate to your user in the bottom-left and click the drop-down.
2. Click **Notifications** to open the Notifications page.
3. On the **Connections** tab, the **Active Notification Subscriptions** section lists all connections you currently receive notifications for.
4. Remove notifications for the PostgreSQL connection by selecting its checkbox and clicking **Remove selected**.
5. To add notifications for a connection, click **+ Add**, select the connection(s) you want, and click **Apply changes**. Add back the connection you just removed.
6. You can do the same for transformations by clicking the **Transformations** tab and repeating the process.
7. You can also control which account-level notifications you receive. Click the **Account** tab.
   - Here you'll find toggles for notifications such as **Monthly spend warning**, **Low spend warning**, and **System Outages**.
8. To disable all notifications for your user, set the **Notifications enabled** toggle at the top of the page to **OFF**.
9. As an Account Administrator, you can also manage notifications for other users and email recipients. Click **Switch Recipient**.
10. Select another user or email recipient in your account.
11. Enable **System Outages** notifications for this user.
12. When finished, click **Back to your notifications** to return to your own settings.

---

## What you did

You've completed the Fivetran Technical Foundations hands-on lab. You created a destination, set up and synced a connection, deployed a Quickstart transformation, and managed notifications.
