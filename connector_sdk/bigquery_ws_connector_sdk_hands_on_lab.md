# Hands-on Lab: Connector SDK (Workstation) (BigQuery)

*BigQuery edition — October 2026. Adapted from the corresponding lab worksheet; validate with the provisioned lab resources before delivery.*

Thank you for registering for our hands-on lab. This worksheet has everything you need to
prepare and follow along. Please read through the requirements first. If you can't meet
them, let us know and we'll rebook you for another workshop.

---

## Objective

Build and deploy a custom connector with the Fivetran Connector SDK: set up a Python
environment, test a sample connector locally with `fivetran debug`, deploy it with
`fivetran deploy`, then build a real connector for an external API from scratch.

## Requirements

- A web browser (Chrome)

Everything else (Python, VS Code, the terminal, and DBeaver) is pre-installed on the Linux
workstation provided for this lab.

## Housekeeping

- You'll be invited to the **CONNECTOR_SDK_HANDS_ON_LAB** Fivetran account.
- **Do not** set up a new account or trial — you'll receive an invite to a dedicated
  Fivetran account before the lab.
- Confirm you received the invite. It's sent to the email you used to register and
  comes from `notifications@fivetran.com`.
    - If you did not receive one, you likely already have a Fivetran account. So you can proceed with logging in with your email and password.
- You'll be provided with a **Linux workstation** accessible in your web browser. The **Gateway URL**,
  **Guacamole Username**, and **Guacamole Password** are provided by your instructor via a
  1Password link.

## What you'll do in this lab

1. Set up a Python virtual environment
2. Install the Connector SDK
3. Test SDK functionality using a sample connector
4. Deploy a test connector to review the flow
5. Create and deploy a connector for a custom API

You have been provided with a Linux workstation accessible in your web browser. Throughout,
all the necessary commands are given for **Linux** and run on the workstation.

---

## Part 1: Accessing the provided resources

**New users**

1. Accept your Fivetran invitation email from `notifications@fivetran.com` (**Accept Invite**)
   and set a password, then log in at `https://fivetran.com/login`. **Do not sign up for a
   new account or trial.** (The set-password page appears only the first time you open the
   invite link — if you open it again and land on the login screen without having set a
   password, click **Forgot your password?** to set one.)
2. You'll go through a new-user flow:
   - When prompted to *Tell us about yourself*, click **Skip**.
   - When asked *What software do you currently use*, select **Salesforce** and click
     **Next** (this is a throwaway selection — the choice doesn't matter here).
   - At *Get ready to set up your first connection*, click **Let's go**.
   - Close the *You're now on updated pricing* pop-up.

**Existing users**

1. Log in with your existing Fivetran credentials (use *Forgot your password?* if needed).

**Everyone**

2. If you belong to more than one Fivetran account, use the account drop-down menu in the
   top left to switch to **`CONNECTOR_SDK_HANDS_ON_LAB`**. (New users land directly in the lab account with no
   account drop-down.)

✅ **Checkpoint:** You're logged in and viewing the `CONNECTOR_SDK_HANDS_ON_LAB` account.


---

## Part 2: Creating a destination

**Google BigQuery**

- Provided by your instructor via a 1Password link. The link includes the following fields:
   - **BigQuery Project ID**: the GCP project that hosts the lab's BigQuery datasets.
   - **BigQuery Service Account**: the email of the service account Fivetran uses to connect.
   - **BigQuery Service Account JSON**: the service account's private key. Copy the entire value, including the opening `{` and closing `}`.
   - **BigQuery Dataset Prefix**: a prefix that is unique to your lab (for example, `bqp001_`). Prepend it to every destination dataset name in this worksheet.
   - **BigQuery Location**: the data location of the lab's datasets (for example, `US`).
   - When you paste these credentials into the destination setup form, make sure you select **SaaS** as the deployment model.

1. In Fivetran, navigate to the **Destinations** tab and click **Add destination**.
2. Search for **BigQuery** and select it.
3. Give the destination the name `<firstname>_<lastname>_bigquery`, replacing `<firstname>` and `<lastname>` with your actual first and last names. Click **Add**.
4. In the **Project ID** field, enter the **BigQuery Project ID** from your credentials.
5. In the **Deployment model** section, select **SaaS**.
6. Set the **Use own Service Account** toggle to **ON**, then paste the full **BigQuery Service Account JSON** value from your credentials into the **Service Account Private Key** field.

   > **Note:** By default, Fivetran connects with a Fivetran-managed service account, which must first be granted the **BigQuery User** role in the GCP project's IAM settings. Attendees don't have IAM access to the lab project, so this lab uses the pre-provisioned service account listed in your credentials instead.

7. For **Data Location**, select the **BigQuery Location** from your credentials.
8. Leave **Use GCP Service Parameter** set to **OFF**.
9. Leave the remaining fields at their default values. Do not make any changes.
10. Click **Save & Test**.
11. Wait for the setup tests to complete. When they pass, you'll see all connection tests marked successful (including **BigQuery Connection** and **BigQuery User Permissions**).
12. Click **View Destination** (or **Continue**) to proceed.

> **Dataset naming:** BigQuery uses `project.dataset.table`; Fivetran destination schemas become datasets. Replace `<dataset_prefix>` with the **BigQuery Dataset Prefix** from your credentials, including its trailing underscore (for example, `bqp001_`). Use your own name as well, such as `bqp001_jane_doe_postgres`. Keep the exact dataset names, including case, throughout the lab.

> **Automatic Platform Connection:** If Fivetran creates a connection named `fivetran_metadata` for your new destination, open **Connections**, verify it belongs to **your** destination, then use **Setup → Delete connection** before creating any other connections. The shared project needs uniquely named datasets. This removes the connection; do not delete shared datasets in BigQuery.

✅ **Checkpoint:** Your BigQuery destination passes its setup tests.

---

## Part 3: Setting up the Python environment

1. Use the **Gateway URL**, **Guacamole Username**, and **Guacamole Password** from the
   1Password link to access your workstation.

2. Once you have logged in, click the **Terminal** icon on the bottom menu.

   > **Tips:** In the workstation terminal, paste with **CTRL + SHIFT + V**. Guacamole's
   > clipboard can occasionally paste empty or the previous item you copied — if that
   > happens, press **CTRL + ALT + SHIFT** to open the Guacamole clipboard panel, paste the
   > text into its box, close the panel and paste again. If the browser session disconnects,
   > click **Reconnect** (your terminal and files stay intact).

3. Create a directory called `connector_sdk` and move into it:

   ```bash
   mkdir connector_sdk
   cd connector_sdk
   ```

4. Create a Python virtual environment:

   ```bash
   python3 -m venv sdk
   ```

5. Activate the virtual environment:

   ```bash
   source sdk/bin/activate
   ```

6. Install the Fivetran Connector SDK:

   ```bash
   pip3 install fivetran-connector-sdk
   ```

7. Confirm the install and see the available commands:

   ```bash
   fivetran version
   fivetran --help
   ```

   You should see the installed version and the commands `init`, `debug`, `deploy`,
   `package`, `reset`, and `version`.

8. Back in the Fivetran dashboard, click your **username > API Key**.

9. Click **Generate new API key**. If prompted, confirm — this invalidates any old key
   and generates a new one.

10. Copy the **Base64-encoded API key**.

11. Open your Connector SDK project in VS Code:

    ```bash
    code .
    ```

    - If you get prompted to choose a password for a keyring, just hit **Cancel** (you may
      have to click it twice).
    - If you are prompted to log in to VS Code, close that pop-up. No login is required.

12. Navigate to the **"..."** menu in VS Code, find **Terminal**, click **New Terminal**,
    and select **Trust Folder & Continue**. The rest of the lab runs in this VS Code
    terminal.

13. The new terminal starts without your virtual environment. Activate it again:

    ```bash
    source sdk/bin/activate
    ```

14. Create a `test.env` file in the root of your project:

    ```bash
    touch test.env
    ```

15. In the VS Code Explorer, double-click `test.env` to open it.

16. Add the following to `test.env`, pasting in the API key you copied, then save via
    **File > Save**:

    ```
    FIVETRAN_API_KEY=<paste-your-base64-api-key-here>
    ```

17. Load the env file into your terminal session:

    ```bash
    export $(grep -v '^#' test.env | xargs)
    ```

18. Confirm the key loaded:

    ```bash
    echo $FIVETRAN_API_KEY
    ```

> **Tip:** `fivetran init` can scaffold a whole project for you (including a runnable
> example and an AI-assistant `AGENTS.md`). We'll build the files by hand in this lab so
> you see each one, but `fivetran init` is the fastest way to start a real project.

✅ **Checkpoint:** You're successfully added your API keys to the project.

---

## Part 4: Creating a sample connector

1. Create the connector files:

   ```bash
   touch connector.py configuration.json
   ```

2. Open the Fivetran **Connector SDK Quickstart** examples on GitHub:
   [Hello Example](https://github.com/fivetran/connector_sdk/blob/main/examples/quickstart/hello/connector.py)

3. Copy the `connector.py` code from the example. In the VS Code Explorer, double-click
   `connector.py`, paste the code in, and save via **File > Save**.

4. Run the debug command to execute your code locally. The first run downloads the
   connector tester, so give it a moment:

   ```bash
   fivetran debug
   ```

   A successful run prints an operations summary (upserts, checkpoints) and finishes
   without errors.

5. List the generated files. You'll see a new `files` directory (and a `__pycache__`):

   ```bash
   ls
   ls files
   ```

6. You'll see `state.json` and `warehouse.db` in `files`. Look at the saved state:

   ```bash
   cat files/state.json
   ```

7. In the VS Code Explorer, expand the **files** directory, right-click `warehouse.db`, and
   select **Copy Path**.

8. Preview the extracted data in DBeaver. Open the **Application Finder** in the bottom
   desktop menu, search for **DBeaver**, and double-click to open it.
   - It takes a moment to load. When the onboarding wizard appears, select the **Simple**
     view and decline any other options.

9. Create a **New Connection** in DBeaver, search for **DuckDB**, select it, and paste the
   copied path to `warehouse.db` into the path field.
   - Click **Test Connection** and select **Yes** when prompted to download the DuckDB
     driver.
   - Confirm, then click **Finish**.

10. Expand `warehouse.db` in the Connection Explorer and navigate to `warehouse > tester`.
    Double-click the table to preview the data.

> **Note:** DuckDB allows only one connection to the database file at a time. If you run
> `fivetran debug` while `warehouse.db` is open in DBeaver, you'll get a "Could not set
> lock on file" error. Close the DBeaver connection before re-running debug.

✅ **Checkpoint:** You have successfully created and tested your first connector.

---

## Part 5: Deploying a connector

Now that you've run the connector locally, push it into Fivetran with `fivetran deploy`.

1. In the command below, replace `dataset_prefix` with your assigned BigQuery Dataset Prefix and `firstname_lastname` with your actual first and last
   names. If you get an overwrite prompt, there's a name conflict — cancel and add a few
   random digits to the connection name.

   ```bash
   fivetran deploy \
     --destination {firstname_lastname}_bigquery \
     --connection {dataset_prefix}{firstname_lastname}_hello \
     --configuration configuration.json
   ```
   - Replace {firstname_lastname} with your actual first and last names.

   > For automated (CI/CD) deploys, add `--non-interactive` so the command doesn't stop
   > to ask about overwriting. (The older `--force` / `-f` flag is deprecated.)

2. In the Fivetran dashboard, search for your connection using your first and last names.

3. Click your connection and start the initial sync. It should take about 30 seconds.

4. Open the **Connector SDK Logs** tab to view the logs your connector generated. Click
   the most recent log to see its details.

5. Open the **Schema** tab to see the tables defined by your `connector.py`, including
   columns and primary keys. This is also where you can de-select or hash columns.

6. Open the **Usage** tab to see how many Monthly Active Rows your connector is using.
   Remember the first 14 days after the initial sync completes are a free-use period.

7. Open the **Setup** tab to test and edit the connection, adjust sync frequency,
   allow/deny schema changes, set delay thresholds, re-sync historical data, or delete
   the connection.

8. Click **Edit Connection**. Here you can change the Python version the connector runs
   on and, if you provided a `configuration.json`, edit configuration values in the UI.

✅ **Checkpoint:** You've successfully deployed your connector and started syncing it.

---

## Part 6: Creating and deploying a "real" connector

You've seen how to set up the environment and deploy a sample connector. Now build one
from scratch using **NewsAPI** as the source. NewsAPI lets you find articles and
breaking headlines from sources across the web through a JSON API.

1. Go to [https://newsapi.org/](https://newsapi.org/) to get an API key.
   - Register with your email address.
   - Enter your first name, email, and a password.
   - Select "I am an individual," agree to the terms, and submit.
   - Copy the displayed API key and save it — you'll use it in `configuration.json`.

2. Set up your development environment as in **Part 3** (new folder, virtual
   environment, SDK install).
   - Create a new working directory
   - Create a new Python virtual environment
   - Install the Connector SDK
   - Your `FIVETRAN_API_KEY` should still be set in your terminal session. If you open a
     new terminal, re-run the `export` command from Part 3 against your `test.env` file.

3. Create `configuration.json`, open it in the VS Code Explorer, and paste in the following,
   replacing the placeholder with your NewsAPI key:

   ```json
   {
       "api_key": "YOUR_NEWS_API_KEY_HERE",
       "pageSize": "5",
       "language": "en"
   }
   ```

4. Create `connector.py`, open it in the VS Code Explorer, and paste in the code skeleton below. Your job is to fill in each numbered step. Use the
   [Connector SDK technical reference](https://fivetran.com/docs/connector-sdk/technical-reference)
   to complete it.

   ```python
   import requests as rq
   import traceback
   import datetime

   # Step 1: Add the three required imports
   #   Connector, Operations as op, Logging as log


   def schema(configuration: dict):
       # Step 2: Return a list defining two tables:
       #   - top_headlines (primary key: url)
       #   - sources        (primary key: id)



   def update(configuration: dict, state: dict):
       # Step 3: Implement the update logic
       top_headlines_url = "https://newsapi.org/v2/top-headlines"
       sources_url = "https://newsapi.org/v2/top-headlines/sources"

       try:
           # Step 3.1: If state has a saved timestamp, start from it;
           #           otherwise look back 7 days for the first run.
           # Step 3.2: Define the end of the time range (now).
           # Step 3.3: Build the request headers using the api_key from configuration.
           # Step 3.4: Build the top_headlines params (from, to, page, language,
           #           sortBy, pageSize) — language and pageSize come from config.

           sync_top_headlines(top_headlines_url, headers, top_headlines_params, state)

           # Step 3.5: Build the sources params (language from config) and sync sources.
           sync_sources(sources_url, headers, sources_params)

           # Step 3.6: Build new_state (the "to" timestamp) and checkpoint it —
           #           call op.checkpoint(...) directly (no yield).
           log.info(f"state updated, new state: {repr(new_state)}")

       except Exception as e:
           raise RuntimeError(f"{e}\n{traceback.format_exc()}")


   def sync_top_headlines(base_url, headers, params, state):
       has_more_pages = True
       while has_more_pages:
           # Step 4: Get the API response via get_api_response().
           # Step 4.1: For each article, op.upsert(...) into "top_headlines".
           # Step 4.2: op.checkpoint(state) after each page.
           has_more_pages, params = pagination(params, response_page)


   def sync_sources(base_url, headers, params):
       # Step 5: Get the response and op.upsert(...) each source into "sources".



   def get_api_response(endpoint_path, headers, params):
       response = rq.get(endpoint_path, headers=headers, params=params)
       response.raise_for_status()
       return response.json()


   def pagination(params, response_page):
       has_more_pages = True
       current_page = int(params["page"])
       total_pages = divmod(int(response_page["totalResults"]), int(params["pageSize"]))[0] + 1
       increment = (current_page and total_pages and current_page < total_pages
                    and current_page * int(params["pageSize"]) < 100)
       if increment:
           params["page"] = current_page + 1
       else:
           has_more_pages = False
       return has_more_pages, params


   # Step 6: Create the Connector object from update and schema.
   ```

   You'll use the [NewsAPI docs](https://newsapi.org/docs/endpoints) to sync the **Top
   Headlines** and **Sources** endpoints. There are six numbered steps; you provide the
   schema and update logic and the two helper functions that pull the data.

5. When you think the code is complete, test it locally:

   ```bash
   fivetran debug --configuration configuration.json
   ```

   A successful run prints an operations summary. The number of upserts will vary based
   on when you run it, since headlines and sources change over time. In DBeaver, you
   should see two tables — `top_headlines` and `sources` — with data.

6. Once local testing succeeds, deploy it into Fivetran by following the steps in
   **Part 5** (use a connection name like `<dataset_prefix>firstname_lastname_news`).
   - Prior to running the deploy command, remove the API Key from the configuration.json

7. In Fivetran, you'll navigate to your connector > **Settings** > **Edit Connection**

8. Add the API key to the **api_key** field and **Test Connection**
    - This is how you can add sensitive credentials or modify settings or credentials without having
    to go through code changes and a connector redeployment.

9. Sync your Connector by clicking **Start Initial Sync** (if a Fivetran promo popover intercepts your first click, dismiss it and click **Start Initial Sync** again).

---

## Full code for Part 6

Try to write the code yourself first — the practice with `schema`, `update`, the
operations, and checkpointing is the point of the exercise, and so is navigating the
docs. That said, the complete, functional version is below. Use it to compare against
yours, or to understand what a working connector looks like. Your code may differ and
still be correct — there are many ways to do this in Python.

**Note the modern style:** operations are called **directly** (`op.upsert(...)`,
`op.checkpoint(...)`) — no `yield`. This is the current SDK convention.

```python
import requests as rq
import traceback
import datetime

from fivetran_connector_sdk import Connector
from fivetran_connector_sdk import Logging as log
from fivetran_connector_sdk import Operations as op


def schema(configuration: dict):
    return [
        {
            "table": "top_headlines",
            "primary_key": ["url"],
            "columns": {
                "source_id": "STRING",
                "source_name": "STRING",
                "published_at": "UTC_DATETIME",
                "author": "STRING",
                "title": "STRING",
                "description": "STRING",
                "url": "STRING",
                "content": "STRING",
            },
        },
        {
            "table": "sources",
            "primary_key": ["id"],
            "columns": {
                "id": "STRING",
                "name": "STRING",
                "description": "STRING",
                "url": "STRING",
                "category": "STRING",
                "language": "STRING",
                "country": "STRING",
            },
        },
    ]


def update(configuration: dict, state: dict):
    top_headlines_url = "https://newsapi.org/v2/top-headlines"
    sources_url = "https://newsapi.org/v2/top-headlines/sources"

    try:
        if "end_timestamp" in state:
            start_timestamp = state["end_timestamp"]
        else:
            start_timestamp = (datetime.datetime.now() - datetime.timedelta(days=7)).strftime(
                "%Y-%m-%dT%H:%M:%S"
            )

        end_timestamp = datetime.datetime.now().strftime("%Y-%m-%dT%H:%M:%S")

        headers = {
            "Authorization": "Bearer {}".format(configuration["api_key"]),
            "accept": "application/json",
        }

        top_headlines_params = {
            "from": start_timestamp,
            "to": end_timestamp,
            "page": 1,
            "language": configuration["language"],
            "sortBy": "publishedAt",
            "pageSize": configuration["pageSize"],
        }

        sync_top_headlines(top_headlines_url, headers, top_headlines_params, state)

        sources_params = {"language": configuration["language"]}
        sync_sources(sources_url, headers, sources_params)

        new_state = {"end_timestamp": end_timestamp}
        log.info(f"state updated, new state: {repr(new_state)}")
        op.checkpoint(state=new_state)

    except Exception as e:
        exception_message = str(e)
        stack_trace = traceback.format_exc()
        raise RuntimeError(f"Error Message: {exception_message}\nStack Trace:\n{stack_trace}")


### helper methods ###
def sync_top_headlines(base_url, headers, params, state):
    has_more_pages = True

    while has_more_pages:
        response_page = get_api_response(base_url, headers, params)
        log.info(str(response_page["totalResults"]) + " results")

        items = response_page.get("articles", [])
        if not items:
            break

        for item in items:
            op.upsert(
                table="top_headlines",
                data={
                    "source_id": item["source"]["id"],
                    "source_name": item["source"]["name"],
                    "published_at": item["publishedAt"],
                    "author": item["author"],
                    "title": item["title"],
                    "description": item["description"],
                    "url": item["url"],
                    "content": item["content"],
                },
            )

        op.checkpoint(state)
        has_more_pages, params = pagination(params, response_page)


def sync_sources(base_url, headers, params):
    response_page = get_api_response(base_url, headers, params)

    for item in response_page.get("sources", []):
        op.upsert(
            table="sources",
            data={
                "id": item["id"],
                "name": item["name"],
                "description": item["description"],
                "url": item["url"],
                "category": item["category"],
                "language": item["language"],
                "country": item["country"],
            },
        )


def get_api_response(endpoint_path, headers, params):
    response = rq.get(endpoint_path, headers=headers, params=params)
    response.raise_for_status()
    return response.json()


def pagination(params, response_page):
    has_more_pages = True

    current_page = int(params["page"])
    total_pages = divmod(int(response_page["totalResults"]), int(params["pageSize"]))[0] + 1

    increment_page_number = (
        current_page
        and total_pages
        and current_page < total_pages
        and current_page * int(params["pageSize"]) < 100
    )

    if increment_page_number:
        params["page"] = current_page + 1
    else:
        has_more_pages = False

    return has_more_pages, params


connector = Connector(update=update, schema=schema)
```

---

## What you did

You've set up the SDK, tested a connector locally with `fivetran debug`, inspected the
data in `warehouse.db`, deployed with `fivetran deploy`, and built a real connector for
a custom API. From here, explore the
[sample connectors](https://github.com/fivetran/fivetran_connector_sdk) for patterns
like authentication, pagination, and incremental syncs — and remember the **Save Me
Time** program can pair you with Fivetran Professional Services for your first
production connector.

## BigQuery references

- [Fivetran BigQuery setup](https://fivetran.com/docs/destinations/bigquery/setup-guide)
