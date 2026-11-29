# Agents Schema add-on worksheets

One Snowflake worksheet per industry, plus NewsAPI: **22 worksheets**. Each starts where a
dbt lab ends, once the attendee's two marts are built, tested and pushed to `lab-work` or
their own branch. Attendees then:

1. open their project in VS Code on the lab workstation and connect dbt and the Snowflake CLI
   with their own key file;
2. publish their dbt project's metadata into an `AGENTS` schema in their own Snowflake
   database (`publish-agents-schema`), next to the marts it describes;
3. ask Claude Code, which has the Agents Schema plugin, a business question and see how it
   answers from metadata with no column documentation;
4. document every column, publish again and publish a skill with the dataset's rules into
   `AGENTS.ROOT` from the project's `agents_skills` folder;
5. ask again and compare: Claude reads the skill and answers from the governed column.

Each worksheet has two tracks for building the marts:

- **Workstation track:** the attendee builds with `dbtf` in their workstation `dev` target and
  publishes to the `AGENTS` schema of their `_DEV` database.
- **dbt Platform track:** the attendee edits in dbt Studio, runs a job in the Production
  environment LabStudios created for them and publishes with
  `publish-agents-schema --target prod` to the `AGENTS` schema of their `_PROD` database.

The lab must be launched in LabStudios with the **Agents Schema** add-on on a Snowflake
destination with individual resources: standalone, or with dbt Platform in per-attendee
template mode. LabStudios provisions a workstation per attendee with VS Code, dbt Fusion, the
Snowflake CLI, `agents-schema`, `publish-agents-schema` and Claude Code with the plugin
enabled, and writes the attendee's `~/.dbt/profiles.yml` and `~/.snowflake/config.toml`. On a
lab with a Production environment both files also hold a `prod` target and a `lab_prod`
connection. The attendee creates the key file from their 1Password item.

| Industry / dataset | Business question | Snowflake | Skill | Variant |
|---|---|---|---|---|
| Agriculture | Coffee price monitoring | [Worksheet](agriculture/snowflake_agents_schema_hands_on_lab.md) | `coffee-price-review` |  |
| Attractions | Air passenger demand | [Worksheet](attractions/snowflake_agents_schema_hands_on_lab.md) | `air-passenger-review` |  |
| Construction | Construction risk review | [Worksheet](construction/snowflake_agents_schema_hands_on_lab.md) | `construction-risk-review` |  |
| Consumer Packaged Goods | Stockout review | [Worksheet](consumer_packaged_goods/snowflake_agents_schema_hands_on_lab.md) | `stockout-review` |  |
| Customer Service | Response-length review | [Worksheet](customer_service/snowflake_agents_schema_hands_on_lab.md) | `customer-service-response-review` |  |
| Energy | Crude price monitoring | [Worksheet](energy/snowflake_agents_schema_hands_on_lab.md) | `wti-crude-price-review` |  |
| Financial Services | Loan amount review | [Worksheet](financial_services/snowflake_agents_schema_hands_on_lab.md) | `loan-amount-review` |  |
| Healthcare | Claim payment reconciliation | [Worksheet](healthcare/snowflake_agents_schema_hands_on_lab.md) | `claim-payment-review` |  |
| Higher Education | Student engagement review | [Worksheet](higher_education/snowflake_agents_schema_hands_on_lab.md) | `student-engagement-review` |  |
| Hospitality | Guest transport review | [Worksheet](hospitality/snowflake_agents_schema_hands_on_lab.md) | `guest-transport-review` |  |
| Insurance | Insurance claim severity | [Worksheet](insurance/snowflake_agents_schema_hands_on_lab.md) | `insurance-claim-review` |  |
| Manufacturing | Material waste review | [Worksheet](manufacturing/snowflake_agents_schema_hands_on_lab.md) | `material-waste-review` |  |
| Media Entertainment | Catalog vintage | [Worksheet](media_entertainment/snowflake_agents_schema_hands_on_lab.md) | `catalog-title-review` |  |
| Pharma | Trial dropout review | [Worksheet](pharma/snowflake_agents_schema_hands_on_lab.md) | `trial-dropout-review` |  |
| Retail | Retail inventory priorities | [Worksheet](retail/snowflake_agents_schema_hands_on_lab.md) | `inventory-priorities-review` | Latest observation per product/store |
| Sales | Renewal review | [Worksheet](sales/snowflake_agents_schema_hands_on_lab.md) | `qbr-renewal-review` |  |
| Supply Chain | Forecast error review | [Worksheet](supply_chain/snowflake_agents_schema_hands_on_lab.md) | `forecast-error-review` |  |
| Telco | Churn review | [Worksheet](telco/snowflake_agents_schema_hands_on_lab.md) | `churn-risk-review` |  |
| Transportation | Arrival delay review | [Worksheet](transportation/snowflake_agents_schema_hands_on_lab.md) | `arrival-delay-review` |  |
| Utilities | Meter consumption review | [Worksheet](utilities/snowflake_agents_schema_hands_on_lab.md) | `meter-consumption-review` |  |
| Weather | High-temperature review | [Worksheet](weather/snowflake_agents_schema_hands_on_lab.md) | `daily-temperature-review` |  |
| NewsAPI | News source coverage | [Worksheet](newsapi/snowflake_agents_schema_hands_on_lab.md) | `news-source-coverage` | Missing-source bucket; untitled articles |

The standard industries share one mart shape (`fct_<industry>_observations` and
`mart_<industry>_review_summary`) and differ only in their source, metric, review rule and
caveats. Retail and NewsAPI have their own marts, so their questions and skills differ.
