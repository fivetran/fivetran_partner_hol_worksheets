# Agents Schema add-on: Retail — Snowflake

*November 2026. This worksheet starts where the Retail dbt lab ends: your marts
are written, tested and pushed. On a provided Linux workstation you publish your dbt project's
metadata into an `AGENTS` schema in your own Snowflake database, then ask Claude Code questions
that it answers by reading that schema.*

## Objective

Make **Retail inventory priorities** answerable by an AI agent. Publish your dbt models' metadata to
the `AGENTS` schema, ask Claude Code a business question, then improve the answer by documenting
your columns and publishing a skill with the dataset's rules.

## Requirements and instructor preparation

- Complete the Retail dbt lab through its final build: `fct_retail_inventory_weekly`,
  `mart_retail_inventory_priorities`, their YAML and the reconciliation test are on your working
  branch, with `review_threshold: 0` in `dbt_project.yml`. Either edition works:
  - **Workstation track:** you did the dbt Wizard CLI lab on this workstation, or you build your
    models here with `dbtf`.
  - **dbt Platform track:** you did the dbt Platform lab and build your models in dbt Studio and
    the **Production** environment of your dbt Platform project.
- A Linux workstation, accessed in your browser, with VS Code (`code`), dbt Fusion (`dbtf`), the
  Snowflake CLI (`snow`), the `agents-schema` CLI, the `publish-agents-schema` command and
  Claude Code (`claude`) pre-installed. Claude Code already has the **Agents Schema** plugin
  enabled and uses the lab's AI model; you don't sign in to it or provide a key.
- Your workstation already has a dbt profile (`~/.dbt/profiles.yml`) with a `dev` target and, if
  your project has a Production environment, a `prod` target. It also has Snowflake CLI
  connections (`~/.snowflake/config.toml`): `lab` for your `_DEV` database and, with a
  Production environment, `lab_prod` for your `_PROD` database. All of them use the same key
  file, which you create in Part 3 if you haven't already.
- Credentials belong only in `~/.dbt/snowflake_key.p8`, never in SQL, YAML, prompts, skills or Git.

## Part 0: Credentials

All of these are in the 1Password link your instructor provided.

- **Gateway URL**, **Guacamole Username** and **Guacamole Password** for your workstation.
- **Git Clone Command** for your copy of the dbt project.
- **Snowflake Private Key**, plus **Snowflake User** and **Snowflake Password** if you view the
  results in the Snowflake web UI (Part 9).
- dbt Platform track: the **dbt Platform** link to your project.

## Part 1: Log in to your workstation

1. Open the **Gateway URL** and sign in with your **Guacamole Username** and
   **Guacamole Password**.
2. Click the **Terminal** icon on the bottom menu.

   > **Tips:** In the workstation, paste with **CTRL + SHIFT + V** in a terminal and
   > **CTRL + V** in a VS Code editor. Guacamole's clipboard can occasionally paste empty
   > or the previous item you copied — if that happens, press **CTRL + ALT + SHIFT** to
   > open the Guacamole clipboard panel, paste the text into its box, close the panel and
   > paste again. If the browser session disconnects, click **Reconnect** (your terminal and
   > files stay intact).

3. Confirm the tools are there:

   ```bash
   agents-schema --version
   snow --version
   claude --version
   dbtf --version
   ```

   You should see `agents-schema 0.0.11`, `Snowflake CLI version: 3.33.0`, a Claude Code
   version and `dbt 2.0.x`. If dbt prints **New version available**, ignore it.

## Part 2: Open your finished dbt project in VS Code

`publish-agents-schema` reads the dbt project in `~/lab-dbt`.

1. If you did the dbt Wizard CLI lab on this workstation, `~/lab-dbt` already exists; skip to
   step 2. Otherwise, go to your home directory and run the **Git Clone Command** from your
   1Password link. It clones your repository into `~/lab-dbt`:

   ```bash
   cd ~
   <paste your Git Clone Command here>
   ```

2. Switch to the branch that holds your finished dbt lab work, and bring it up to date: `lab-work`
   if you did the dbt Platform lab, or the branch you pushed in the dbt Wizard CLI lab:

   ```bash
   cd ~/lab-dbt
   git switch lab-work
   git pull
   ```

3. Open the project in VS Code:

   ```bash
   code ~/lab-dbt
   ```

   - If you're prompted to choose a password for a keyring, click **Cancel** (you may have to
     click it twice).
   - If you're prompted to sign in to VS Code, close that pop-up. No sign-in is required.
   - If VS Code asks whether you trust the authors of the files in this folder, choose
     **Yes, I trust the authors**.

4. Open a terminal inside VS Code: **Terminal → New Terminal** (or the **...** menu →
   **Terminal → New Terminal**). It opens in `~/lab-dbt`. Run the rest of this worksheet in this
   terminal, and edit files in the VS Code editor.

5. Confirm the exercise files are there:

   ```bash
   ls models/marts tests
   grep -A3 '^vars:' dbt_project.yml
   ```

   You should see `fct_retail_inventory_weekly.sql`, `mart_retail_inventory_priorities.sql`,
   `_retail__addon_models.yml` and `assert_retail_addon.sql`, and your
   `source_database`, `source_schema` and `review_threshold: 0` variables. If any are
   missing, finish the dbt lab first, or copy them from the
   [answer appendix](../../manual/retail/snowflake_manual_dbt_platform_hands_on_lab.md#full-answer)
   with your own source identifiers.

> **Checkpoint:** VS Code shows `~/lab-dbt` on your working branch, with the four exercise files.

## Part 3: Connect dbt and the Snowflake CLI

dbt and the Snowflake CLI (which Claude Code uses to query Snowflake) connect as you with the
same private key file.

1. If `~/.dbt/snowflake_key.p8` doesn't exist yet, create it from the **Snowflake Private Key**
   field in your 1Password link. Create the empty file, readable only by you, and open it:

   ```bash
   touch ~/.dbt/snowflake_key.p8
   chmod 600 ~/.dbt/snowflake_key.p8
   code ~/.dbt/snowflake_key.p8
   ```

   Paste all of the key into the editor tab, including the `-----BEGIN PRIVATE KEY-----` and
   `-----END PRIVATE KEY-----` lines, save with **CTRL + S** (or **File → Save**) and close the
   tab. Never commit or share this file.

2. Check dbt:

   ```bash
   dbtf debug
   ```

   The connection test must be **OK**.

3. Check the Snowflake CLI:

   ```bash
   snow connection test
   ```

   **Status** must be **OK**, with **Connection name** `lab`, your own **User** and **Role**,
   and your database ending in `_DEV`. If either test fails, re-open the key file and check the
   paste (an incomplete paste is the usual cause).

> **Checkpoint:** `dbtf debug` and `snow connection test` both connect as you.

## Part 4: Choose where your marts live

The `AGENTS` schema records where each model lives, using the dbt target you publish from, and
it is created in that target's database. Publish from the target that holds your finished marts.
Follow **4A** or **4B**, then fill in the table at the end of this part.

### 4A: Workstation track

Your marts live in your workstation's `dev` target: database ending in `_DEV`, schema
`dbt_<your suffix>`.

1. Build them, so they are current:

   ```bash
   dbtf build --select +mart_retail_inventory_priorities
   ```

   The build must finish with every model and test passing.

2. Record your profile's schema:

   ```bash
   grep -E 'database|schema' ~/.dbt/profiles.yml
   ```

In this track, `publish-agents-schema` runs with no options and every `snow` command uses your
default `lab` connection.

### 4B: dbt Platform track

Your finished marts live where your project's **Production** environment builds: database ending
in `_PROD`, schema `DBT_PROD`. Your Studio schema is only your development sandbox.

1. In your own browser, open your **dbt Platform** project and go to **Orchestration → Jobs**.
   If you already have a job in the **Production** environment that builds the marts, open it.
   Otherwise choose **Create job → Deploy job**. Set **Job name** to `retail_agents_schema`
   and check that **Environment** is **Production**. Replace the default `dbt build` command
   with:

   ```text
   dbt build --select +mart_retail_inventory_priorities
   ```

   Leave **Run on schedule** and **Run when another job finishes** off, and click **Save**.

2. Click **Run now**. Open **Orchestration → Runs** and wait for the run to succeed, which takes
   about 30 seconds. The run shows **Production**, branch `lab-work` and the commit it built:
   the Production environment always builds what you last pushed to `lab-work`.

3. Back in the workstation terminal, check that your `prod` target and `lab_prod` connection
   reach the finished marts:

   ```bash
   dbtf debug --target prod
   snow connection test --connection lab_prod
   snow sql --connection lab_prod -q "show views in schema DBT_PROD"
   ```

   `dbtf debug` must be **OK**, the connection test must show your database ending in `_PROD`,
   and the views must include `FCT_RETAIL_INVENTORY_WEEKLY` and
   `MART_RETAIL_INVENTORY_PRIORITIES`. If the `prod` target or the `lab_prod` connection is
   missing, your workstation predates this add-on's Production support; ask your instructor.

4. Make `lab_prod` the default connection for this terminal, so every `snow` command below
   and Claude Code use your `_PROD` database:

   ```bash
   export SNOWFLAKE_DEFAULT_CONNECTION_NAME=lab_prod
   ```

   The setting lasts until you close the terminal. If you open a new terminal, run it again.

In this track, run `publish-agents-schema --target prod` wherever this worksheet says
`publish-agents-schema`.

### Your values

| Placeholder | 4A: Workstation track | 4B: dbt Platform track | Your value |
|---|---|---|---|
| `<AGENTS_DATABASE>` | The `database` in your `dev` target, ending in `_DEV` | Your database ending in `_PROD` | |
| `<MODEL_SCHEMA>` | The `schema` in your `dev` target, for example `dbt_ab12cd34` | `DBT_PROD` | |
| Publish command | `publish-agents-schema` | `publish-agents-schema --target prod` | |

> **Checkpoint:** The marts are built in `<AGENTS_DATABASE>.<MODEL_SCHEMA>`.

## Part 5: Publish your project's metadata

1. Publish, with the publish command from your table:

   ```bash
   publish-agents-schema
   ```

   It parses the project and ends with
   `publish-agents-schema: published to the AGENTS schema of <AGENTS_DATABASE>`. The summary
   line counts what it published, for example `19 models, 24 columns, 19 deps`.

2. Look at the entry point every agent reads first:

   ```bash
   snow sql -q "select provider, key, left(content, 80) as content from AGENTS.ROOT order by 1, 2"
   ```

   The `dbt` rows point agents at three tables: `AGENTS.DBT_MODEL` (one row per model),
   `AGENTS.DBT_COLUMN` (one row per documented column) and `AGENTS.DBT_DEPENDENCY` (the DAG).
   The `skills` rows are skills shipped with the schema.

3. Find your marts the way an agent would:

   ```bash
   snow sql -q "select name, database_name, schema_name, materialization, description from AGENTS.DBT_MODEL where name in ('fct_retail_inventory_weekly', 'mart_retail_inventory_priorities')"
   ```

   Both rows show `<AGENTS_DATABASE>`, `<MODEL_SCHEMA>`, `view` and the descriptions from your
   YAML.

4. Now look at what an agent learns about the summary's columns:

   ```bash
   snow sql -q "select column_name, data_type, description from AGENTS.DBT_COLUMN where model_id like '%mart_retail_inventory_priorities' order by 1"
   ```

   Only the columns your YAML lists appear, and `DATA_TYPE` and `DESCRIPTION` are empty: the
   dbt lab's YAML names columns only to test them. Most columns, such as `region` and
   `days_of_supply`, aren't listed at all.

> **Checkpoint:** `AGENTS.DBT_MODEL` lists your two marts in `<AGENTS_DATABASE>.<MODEL_SCHEMA>`.

## Part 6: Ask Claude Code

1. Start Claude Code in your project, from the VS Code terminal:

   ```bash
   claude
   ```

   The first time, Claude Code asks whether you trust this folder. The highlighted choice is
   **No, exit**: press the **Down** arrow to select **Yes, I trust this folder**, then press
   **Enter**. The banner then shows **Sonnet 5 · Amazon Bedrock** and says auto mode is on.

2. Type `/skills` and press **Enter**. The list must include `agents-schema:agents-schema-search`
   and `agents-schema:connect-warehouse`, both marked **locked by plugin**. If they're missing,
   type `/reload-plugins`, press **Enter** and check again. Press **Esc** to close the list
   before you type anything else; text typed while it's open goes into its search box. If
   **Esc** doesn't close it, press it again.

3. Ask:

   ```text
   Using the AGENTS metadata schema in my Snowflake database, how many product/store pairs need
   replenishment, and which regions have the most? Show the SQL you ran.
   ```

4. Wait for the answer, which takes about a minute. In auto mode, Claude runs read-only `snow`
   commands without asking you first, and shows them collapsed as **Ran N shell commands**.
   Press **CTRL + O** to expand the full transcript and read each query; each one is marked
   **Allowed by auto mode classifier**. Press **Esc** to return. It typically starts with
   `select * from AGENTS.ROOT` and searches `AGENTS.DBT_MODEL` for the retail models.
   Every query it runs must be a read-only `select`, `show` or `describe`. If Claude does ask
   before running a command, read it and approve it only if it's read-only.

5. Note how it got there. Because `AGENTS.DBT_COLUMN` has no column descriptions or types,
   Claude typically looks the columns up itself (`DESCRIBE TABLE` or
   `INFORMATION_SCHEMA.COLUMNS`). It may count rows in `fct_retail_inventory_weekly`, where each
   product/store appears once per week, or recompute the flag instead of reading
   `needs_replenishment` from the latest observation.

| Question | Your result |
|---|---|
| Pairs that need replenishment | |
| Queries Claude ran | |
| Did it count weekly rows, or read the latest observation? | |

6. Type `/exit` and press **Enter** to leave Claude Code.

## Part 7: Document your columns

Agents can only follow definitions they can read. Add a description to every column of both
marts, and a `data_type` to the columns the marts compute (dates, flags, the key and
`synced_at`). Source columns keep their source types, so they get a description only.

1. Open `models/marts/_retail__addon_models.yml`:
   - **Workstation track:** in the VS Code Explorer, double-click the file.
   - **dbt Platform track:** open **Studio** in your dbt Platform project. If the branch at the
     top of the file explorer isn't `lab-work`, click **Change branch**, choose `lab-work` and
     click **Checkout** (`main` is read-only). In the **File explorer**, expand `models` and
     `marts` and click the file. Make this change in Studio only, so your workstation copy and
     Studio don't conflict.

2. Replace its whole contents with this version and save (**CTRL + S** in VS Code, or **Save**
   at the top right in Studio). The tests are unchanged; only the column descriptions, data
   types and two new column entries are added:

```yaml
version: 2
models:
  - name: fct_retail_inventory_weekly
    description: "One row per weekly inventory row_id, with product and store context."
    columns:
      - name: row_id
        description: "Source key of the weekly inventory row. One row per row_id."
        data_tests:
          - unique
          - not_null
      - name: product_id
        description: "Product of the observation; joins to the product directory."
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('stg_retail__inv_products')
                field: product_id
      - name: store_id
        description: "Store of the observation; joins to the store directory."
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('stg_retail__inv_stores')
                field: store_id
      - name: product_name
        description: "Product name from the product directory."
      - name: category
        description: "Product category from the product directory."
      - name: store_name
        description: "Store name from the store directory."
      - name: region
        description: "Store region from the store directory."
      - name: inventory_date
        description: "Week of the observation, converted safely to a date."
        data_type: date
        data_tests:
          - not_null
      - name: is_anomaly
        description: "Source anomaly flag for the week, converted safely to a boolean."
        data_type: boolean
        data_tests:
          - not_null
      - name: current_stock_level
        description: "Units in stock at the store that week."
      - name: weekly_sales_volume
        description: "Units sold at the store that week."
      - name: days_of_supply
        description: "Days the current stock covers at the current sales rate."
        data_tests:
          - not_null
      - name: restock_lead_time_days
        description: "Product restock lead time in days plus the review_threshold buffer (0 days). Already adjusted; never add the buffer again."
        data_tests:
          - not_null
      - name: synced_at
        description: "When Fivetran last synced the source row (renamed from _fivetran_synced)."
        data_type: timestamp_tz
  - name: mart_retail_inventory_priorities
    description: "One latest observation per product/store, with deterministic row_id tie-breaking."
    columns:
      - name: product_store_key
        description: "Hash of the product_id and store_id pair; one row per pair."
        data_type: varchar
        data_tests:
          - unique
          - not_null
      - name: row_id
        description: "The weekly row chosen as the pair's latest observation."
        data_tests:
          - unique
          - not_null
          - relationships:
              arguments:
                to: ref('fct_retail_inventory_weekly')
                field: row_id
      - name: product_id
        description: "Product of the pair."
      - name: product_name
        description: "Product name from the product directory."
      - name: category
        description: "Product category from the product directory."
      - name: store_id
        description: "Store of the pair."
      - name: store_name
        description: "Store name from the store directory."
      - name: region
        description: "Store region from the store directory."
      - name: inventory_date
        description: "Date of the pair's latest observation."
        data_type: date
        data_tests:
          - not_null
      - name: is_anomaly
        description: "Source anomaly flag of the latest observation."
        data_type: boolean
      - name: current_stock_level
        description: "Units in stock in the latest observation."
      - name: weekly_sales_volume
        description: "Units sold in the latest observation's week."
      - name: days_of_supply
        description: "Days of supply in the latest observation."
      - name: restock_lead_time_days
        description: "Restock lead time in days, already including the review_threshold buffer."
      - name: needs_replenishment
        description: "True when days_of_supply is below restock_lead_time_days in the latest observation. This is the governed replenishment flag."
        data_type: boolean
        data_tests:
          - not_null
      - name: synced_at
        description: "When Fivetran last synced the source row (renamed from _fivetran_synced)."
        data_type: timestamp_tz
```

3. Rebuild, so the tests confirm the YAML still matches the models:
   - **Workstation track:** in the VS Code terminal, run
     `dbtf build --select +mart_retail_inventory_priorities`.
   - **dbt Platform track:** under **Version control** in Studio, click **Commit and sync**,
     enter the message `Document the retail marts` and click **Commit Changes**. Run your
     Production job from Part 4B again (**Run now**); its run builds and tests the marts from
     the new commit. When it succeeds, run `git pull` in the VS Code terminal. If your Studio is
     connected, you can also run `dbt build --select +mart_retail_inventory_priorities` in
     Studio before you commit.

   Every model and test must pass.

4. Publish again, with your publish command:

   ```bash
   publish-agents-schema
   ```

   The published column count goes up (for example from 24 to 31).

5. Run the Part 5 column query again. Every column of the priorities mart now has a description,
   including `needs_replenishment`.

> **Checkpoint:** `AGENTS.DBT_COLUMN` describes every column of both marts.

## Part 8: Publish the dataset's rules as a skill

Column descriptions say what each column means. A skill tells an agent how to use them. In the
Agents Schema, a skill is a Markdown file that `publish-agents-schema` publishes as a row of
`AGENTS.ROOT`, next to your models' metadata, so any agent that reads the schema finds it.
`publish-agents-schema` publishes every `.md` file in your project's `agents_skills` folder.

1. Create `agents_skills/inventory-priorities-review.md` in your project:
   - **Workstation track:** in the VS Code Explorer, hover over `LAB-DBT`, click **New Folder**
     and name it `agents_skills`. Right-click `agents_skills`, choose **New File** and name it
     `inventory-priorities-review.md`.
   - **dbt Platform track:** in the Studio **File explorer**, right-click the project folder at
     the top, choose **New Folder** and name it `agents_skills`. Right-click `agents_skills`,
     choose **New File** and name it `inventory-priorities-review.md`. (Studio can't create a file and
     its folder in one step.)

2. Paste this content, replace `<MODEL_SCHEMA>` with your value from Part 4 in capital letters
   (for example `DBT_AB12CD34` or `DBT_PROD`), and save:

   ```markdown
   ---
   description: Use when answering questions about retail inventory, replenishment needs, stock levels or days of supply in the retail marts.
   uses:
     tables:
       - <MODEL_SCHEMA>.MART_RETAIL_INVENTORY_PRIORITIES
       - <MODEL_SCHEMA>.FCT_RETAIL_INVENTORY_WEEKLY
   ---

   # Retail inventory priorities

   - The governed table is `mart_retail_inventory_priorities`, one row per product/store: its latest weekly observation. Find its database and schema in `AGENTS.DBT_MODEL`.
   - Answer "what needs replenishment" from the `needs_replenishment` column of that mart. Never count weekly rows from `fct_retail_inventory_weekly`: each product/store appears once per week there.
   - `restock_lead_time_days` already includes the `review_threshold` buffer (0 days). Do not add it again or recompute the flag from the product directory.
   - This is historical inventory, not a demand forecast. Do not filter by today's date.
   ```

   The `uses` list declares which tables the skill may use. The schema publishes it to
   `AGENTS.SKILL_USE`, so agents can find the skills for a table.

3. dbt Platform track only: **Commit and sync** the file to `lab-work` with the message
   `Add the inventory priorities skill`, then run `git pull` in the VS Code terminal. The skill
   isn't a dbt model, so you don't need to rerun the Production job for it.

4. Publish again, with your publish command. The summary now also counts
   `skills: 1 skills, 2 uses`. Check the new rows:

   ```bash
   publish-agents-schema
   snow sql -q "select provider, key from AGENTS.ROOT where key like 'skill/%' order by 1, 2"
   snow sql -q "select skill_key, use_kind, object_ref from AGENTS.SKILL_USE order by 1, 3"
   ```

   `AGENTS.ROOT` has a `user` row with key `skill/inventory-priorities-review`, next to the schema's
   own `skill/agents-schema-analyst`, and `AGENTS.SKILL_USE` lists your two tables.

   > **Note:** Publishing adds and updates skills but never removes one. If you rename or delete
   > a skill file, its old row stays in `AGENTS.ROOT`.

5. Start Claude Code again and ask:

   ```bash
   claude
   ```

   ```text
   How many product/store pairs need replenishment, and which regions have the most? Explain
   which observation you used for each pair. Show the SQL you ran.
   ```

6. Compare with Part 6. Claude reads your skill from `AGENTS.ROOT`, looks the mart up in
   `AGENTS.DBT_MODEL`, and answers from `needs_replenishment` in
   `mart_retail_inventory_priorities`, one latest observation per product/store, usually in two or
   three queries.

   > **Note:** If every product/store has only one week of data, counting weekly rows and
   > reading the latest observation give the same number. The governed column is still the
   > right one: it stays correct as weeks accumulate.

| Run | Answer | Queries | Source of the answer |
|---|---|---|---|
| Part 6 (no column docs, no skill) | | | |
| Part 8 (documented, with skill) | | | |

7. Type `/exit` and press **Enter** to leave Claude Code.

> **Checkpoint:** Claude finds your published skill and answers from the governed `needs_replenishment`
> column.

## Part 9 (optional): See the AGENTS schema in the Snowflake web UI

1. In your own browser, open `https://<Snowflake Account>.snowflakecomputing.com` (or the
   **Snowflake Hostname** if your 1Password link lists one) and sign in with your
   **Snowflake User** and **Snowflake Password**.

   > **MFA enrollment:** Snowflake requires multi-factor authentication for password
   > sign-ins. The first time you sign in, enroll when prompted. We recommend **Passkey**.

2. Open **Horizon Catalog → Database Explorer** (or **Data → Databases**), expand
   `<AGENTS_DATABASE>` and open the `AGENTS` schema. Preview `ROOT`, `DBT_MODEL` and
   `DBT_COLUMN`.

> You can read your own databases only; your role cannot see other attendees' data.

## Part 10: Commit and push your work

dbt Platform track: you already committed both files from Studio. Run `git status` in the VS
Code terminal. At most `.gitignore` shows as modified (dbt adds `dbt_internal_packages/` to it);
leave it out. Skip the rest of this part.

Workstation track:

1. Check what changed. Only the YAML and the skill should appear, and no key file:

   ```bash
   git status
   ```

   dbt may also have added `dbt_internal_packages/` to `.gitignore`; you can leave that
   change out.

2. Commit and push:

   ```bash
   git add models/marts/_retail__addon_models.yml agents_skills/inventory-priorities-review.md
   git commit -m "Document the retail marts for the AGENTS schema"
   git push
   ```

   You can also use VS Code's **Source Control** view to stage, commit and push the same two
   files.

> **Checkpoint:** Your documented YAML and the skill are on your working branch.

## What you did

You published your dbt project's metadata into an `AGENTS` schema next to your finished marts,
saw how an agent discovers models through it, and improved its answer by documenting every
column and publishing the dataset's rules as a skill in the same schema. The agent now reads a
governed definition instead of guessing one.

## References

- [dbt-labs/agents_schema](https://github.com/dbt-labs/agents_schema)
- [Retail dbt Platform lab (manual edition)](../../manual/retail/snowflake_manual_dbt_platform_hands_on_lab.md)
- [Retail dbt Wizard CLI lab](../../wizard/cli/retail/snowflake_wizard_cli_hands_on_lab.md)
- [Snowflake CLI connections](https://docs.snowflake.com/en/developer-guide/snowflake-cli/connecting/configure-connections)
