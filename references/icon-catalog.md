# Snowflake Icon Catalog — Architecture Diagram Reference

> **Source**: 270 official Snowflake branded icons extracted from slides 65–70 of the
> Snowflake PPTX template (January 2026). Stored in `assets/icons/` as 400px PNG files
> in Snowflake Blue (#29B5E8) with dark navy (#11567F) accents.

## 1. How to Use Icons in HTML Architecture Diagrams

### 1.1 Embedding Method — Base64 Data URIs

Since architecture HTML files must be **self-contained** (Section 8 of `html-architecture.md`),
icons are embedded as base64 data URIs at generation time. The skill reads the PNG file from
`assets/icons/` and converts it inline:

```html
<img src="data:image/png;base64,{BASE64_STRING}" alt="{label}" class="comp-icon" />
```

### 1.2 Icon CSS (add to the `<style>` block)

```css
.comp-icon {
  width: 32px;
  height: 32px;
  margin-bottom: 6px;
  opacity: 0.85;
  object-fit: contain;
}
.comp-card {
  /* existing card styles from html-architecture.md Section 3.4 */
  display: flex;
  flex-direction: column;
  align-items: center;
}
```

### 1.3 Component Card HTML Pattern

Replace the emoji-based pattern with:

```html
<div class="comp-card">
  <img src="data:image/png;base64,..." alt="Dynamic Tables" class="comp-icon" />
  <div class="comp-name">Dynamic Tables</div>
  <div class="comp-detail">Incremental refresh pipeline</div>
</div>
```

### 1.4 Pre-built Base64 Cache (PREFERRED)

A persistent cache of all 270 icons as base64 data URIs is stored at:

```
assets/icons_b64_cache.json
```

This file is a JSON dict mapping icon key (filename without `.png`) to its full
`data:image/png;base64,...` data URI string. It is ~5.3 MB and is generated once
by running `python3 /tmp/build_icon_cache.py` (or equivalent).

**To use the cache at generation time:**

```python
import json, os

CACHE_PATH = os.path.expanduser(
    "~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons_b64_cache.json"
)

with open(CACHE_PATH) as f:
    ICON_CACHE = json.load(f)

def icon_data_uri(key):
    """Look up a pre-computed base64 data URI by icon key (filename without .png)."""
    return ICON_CACHE.get(key, "")
```

If the cache file does not exist, regenerate it by running:

```python
import base64, os, json
ICONS_DIR = os.path.expanduser("~/.snowflake/cortex/skills/isf-solution-onboarding/assets/icons")
cache = {}
for fname in sorted(os.listdir(ICONS_DIR)):
    if fname.endswith(".png"):
        with open(os.path.join(ICONS_DIR, fname), "rb") as f:
            cache[fname.replace(".png", "")] = f"data:image/png;base64,{base64.b64encode(f.read()).decode('ascii')}"
with open(ICONS_DIR.replace("/icons", "/icons_b64_cache.json"), "w") as f:
    json.dump(cache, f)
```

> **Note for LLM-generated HTML**: The skill should load the cache, select only
> the ~10-20 icons needed for the specific architecture, and inject those data
> URIs into the HTML generation prompt as pre-computed variables. Do NOT ask the
> LLM to generate base64 strings — they must come from the cache file.

## 2. Icon Mapping — Snowflake Products & Features

Use these icons when the component name matches a Snowflake product or feature
from the ISF JSON `snowflakeProducts` or `platformCapabilities` fields.

| Snowflake Product / Feature | Icon Filename | Search Keywords |
|------------------------------|---------------|-----------------|
| Snowflake (general) | `snowflake_database_general.png` | snowflake, platform |
| Snowflake Cortex | `snowflake_cortex.png` | cortex, llm, ai functions, ai_complete |
| Snowflake Copilot | `snowflake_copilot.png` | copilot, assistant |
| Snowflake Horizon | `snowflake_horizon.png` | horizon, governance, compliance |
| Snowflake Marketplace | `snowflake_marketplace.png` | marketplace, data sharing, listings |
| Snowflake Native App | `snowflake_native_app.png` | native app, application package |
| Snowpark | `snowpark.png` | snowpark, python, java, scala udf |
| Snowpark Container Services | `snowpark_containers.png` | spcs, containers, gpu, docker |
| Streamlit in Snowflake | `streamlit_in_snowflake.png` | streamlit, sis, dashboard, app |
| Snowflake Trail | `snowflake_trail.png` | trail, quickstart |
| Dynamic Tables | `dynamic_tables.png` | dynamic tables, incremental, dt |
| Iceberg Tables | `iceberg_tables.png` | iceberg, apache iceberg, open table |
| Hybrid Tables | `hybrid_tables.png` | hybrid tables, htap, unistore |
| External Tables | `external_tables.png` | external tables, data lake |
| Document AI | `document_ai.png` | document ai, ocr, pdf extraction |
| Universal Search | `universal_search.png` | universal search, search optimization |
| Snowflake Notebooks | `snowflake_database_general.png` | notebooks (use general icon) |

## 3. Icon Mapping — Architecture Component Types

These map to the component categories used in the 5-column architecture layout.

### 3.1 Data Sources (Column 1 — External)

| Component Type | Icon Filename | Search Keywords |
|----------------|---------------|-----------------|
| Database / Data Store | `database_general.png` | database, rdbms, data store, source system |
| Cloud Storage (S3) | `aws_s3_bucket.png` | s3, aws, amazon |
| Cloud Storage (Azure) | `microsoft_azure_blob.png` | azure, blob, adls |
| Cloud Storage (GCS) | `gcs.png` | gcs, google cloud storage |
| Cloud (generic) | `cloud.png` | cloud, saas, external |
| Kafka / Streaming | `kafka_connectors.png` | kafka, streaming, event |
| Third-party System | `3rd_party.png` | third party, external system, ehr, pacs |
| Third-party Apps | `3rd_party_apps.png` | third party apps, saas apps |
| IoT Devices | `iot.png` | iot, sensors, devices, edge |
| API / Integration | `network.png` | api, rest, integration, endpoint |
| Hadoop / Legacy | `hadoop.png` | hadoop, hdfs, legacy, migration |
| Structured Data | `structured_data.png` | structured, relational, tabular |
| Semi-structured Data | `semi_structured_data.png` | semi-structured, json, xml, variant |
| Unstructured Data | `unstructured_data.png` | unstructured, files, documents, images |
| Multimedia | `multimedia_assets.png` | multimedia, mixed media, assets |
| EHR / Clinical | `patient_data.png` | ehr, clinical, patient, fhir, hl7 |

### 3.2 Ingest & Store (Column 2 — Snowflake)

| Component Type | Icon Filename | Search Keywords |
|----------------|---------------|-----------------|
| Stage / Landing | `storage.png` | stage, landing, raw, ingest |
| Table | `table_main.png` | table, base table |
| View | `view.png` | view, secure view |
| Schema | `schema.png` | schema, namespace |
| Volume | `volume.png` | volume, directory |
| Stream | `stream.png` | stream, cdc, change tracking |
| Pipe / Snowpipe | `pipe.png` | pipe, snowpipe, auto-ingest |
| Task | `task.png` | task, scheduling, cron |
| Dynamic Tables | `dynamic_tables.png` | dynamic table, incremental |
| Iceberg Tables | `iceberg_tables.png` | iceberg, open table format |
| Data Lake | `data_lake.png` | data lake, lakehouse |
| Data Warehouse | `data_warehouse.png` | data warehouse, dwh, edw |
| File Formats | `generic_file.png` | file format, csv, parquet, json, avro |
| CSV | `csv_general.png` | csv |
| JSON | `json_general.png` | json |
| Parquet | `parquet.png` | parquet, columnar |
| Avro | `avro.png` | avro |
| XML | `xml_general.png` | xml |

### 3.3 GPU / Compute (Column 3 — Snowflake)

| Component Type | Icon Filename | Search Keywords |
|----------------|---------------|-----------------|
| Virtual Warehouse | `virtual_warehouse.png` | warehouse, compute, query |
| Snowpark Container Services | `snowpark_containers.png` | spcs, containers, gpu, docker |
| Function (UDF) | `function.png` | udf, function, user-defined |
| Stored Procedure | `stored_procedure.png` | stored procedure, sproc |
| Snowpark | `snowpark.png` | snowpark, dataframe, python |
| Processing | `processes.png` | processing, compute, batch |
| Performance | `performance_scale.png` | performance, scale, optimization |
| SQL | `sql_vector.png` | sql, query engine |
| JavaScript UDF | `javascript.png` | javascript, js udf |

### 3.4 ML / AI Platform (Column 4 — Snowflake)

| Component Type | Icon Filename | Search Keywords |
|----------------|---------------|-----------------|
| Snowflake Cortex | `snowflake_cortex.png` | cortex, llm, ai functions |
| AI / ML (general) | `ai_ml.png` | ai, ml, machine learning, model |
| Data Science | `data_science.png` | data science, ml training, experiment |
| Document AI | `document_ai.png` | document ai, ocr, extraction |
| Model Registry | `ai_ml.png` | model registry, mlflow, model |
| Snowflake Copilot | `snowflake_copilot.png` | copilot, assistant, nl2sql |
| Notebooks | `code.png` | notebook, jupyter, ipynb |

### 3.5 Outputs & Consumers (Column 5)

| Component Type | Icon Filename | Search Keywords |
|----------------|---------------|-----------------|
| Analytics / BI | `analytics_statistics.png` | analytics, bi, reporting, dashboard |
| Embedded Analytics | `embedded_analytics.png` | embedded analytics, white-label |
| Streamlit App | `streamlit_in_snowflake.png` | streamlit, app, dashboard |
| Results / Output | `results.png` | results, output, downstream |
| Web Application | `web_app.png` | web app, frontend, portal |
| Mobile App | `mobile.png` | mobile, ios, android |
| Data Sharing | `sharing.png` | sharing, data share, cross-account |
| Marketplace Listing | `snowflake_marketplace.png` | marketplace, listing, monetization |
| Spreadsheet / Export | `spreadsheet.png` | spreadsheet, excel, export, csv |
| Users / Consumers | `users_composed.png` | users, consumers, end users |
| Data Provider | `provider.png` | provider, publisher |
| Geospatial | `geospatial_analytics.png` | geospatial, maps, location |

## 4. Icon Mapping — Security & Governance

Used in the Governance & Compliance strip (Section 4, item 5 in `html-architecture.md`).

| Governance Concept | Icon Filename | Search Keywords |
|--------------------|---------------|-----------------|
| RBAC / Access Control | `access.png` | rbac, access control, roles |
| Data Masking | `masking.png` | masking, dynamic masking, pii |
| Row Access Policy | `row_access.png` | row access, row-level security |
| Tagging | `tag_general.png` | tag, classification, sensitivity |
| Policy | `policy.png` | policy, network policy, security policy |
| Encryption / Security | `secure.png` | encryption, tls, key management |
| Secure Data Sharing | `secure_data.png` | secure sharing, data clean room |
| Horizon Governance | `snowflake_horizon.png` | horizon, governance suite |
| Security (composed) | `security_composed.png` | security, infosec, compliance |
| Audit / Logging | `log.png` | audit, logging, access history |
| Alert / Monitoring | `alert.png` | alert, monitoring, anomaly |

## 5. Icon Mapping — Industry Verticals

Used when the ISF JSON `_meta.industry_id` or solution domain matches an industry.

| Industry | Icon Filename | Search Keywords |
|----------|---------------|-----------------|
| Healthcare (general) | `digital_health.png` | healthcare, health, hcls |
| Life Sciences | `life_science.png` | life science, biotech, research |
| Pharma | `pharma_main.png` | pharma, pharmaceutical, drug |
| Patient Data | `patient_data.png` | patient, clinical, ehr |
| Insurance | `insurance.png` | insurance, claims, underwriting |
| Banking | `banking_main.png` | banking, bank, financial services |
| Finance | `finance.png` | finance, fintech, trading |
| E-Commerce | `ecommerce_main.png` | ecommerce, retail, commerce |
| Media / Platforms | `media_platforms_main.png` | media, publishing, content |
| Telecom | `telecom.png` | telecom, telco, communications |
| Education | `education_k_12_main.png` | education, edtech, learning |
| IoT | `iot.png` | iot, connected, sensors |
| Gaming | `gaming.png` | gaming, games, esports |

## 6. Full Icon Inventory

All 270 icons in `assets/icons/`. For icons not listed in the mappings above,
match by filename similarity to the component name.

```
3rd_party_apps.png          3rd_party.png               accelerated_analytics.png
access.png                  accountadmin.png             aggregate.png
ai_ml.png                   alert.png                   all_your_data.png
analytics_statistics.png    application.png              applications.png
architecture.png            audio.png                    auto_main.png
auto_vector.png             avro.png                     aws_s3_bucket.png
back_up.png                 banking_main.png             banking_vector.png
be_excellent.png            blog_2.png                   blog.png
calendar.png                capacity.png                 case_study.png
checkmark.png               cloud.png                    code.png
collaboration.png           communicate.png              concurrency.png
consolidate.png             contact_sales.png            copy.png
corporate.png               cost_savings.png             cpg.png
csv_general.png             csv_ref_arch.png             cube.png
data_analytics_applications.png  data_engineering.png    data_lake.png
data_monetization.png       data_providers.png           data_science.png
data_sheet.png              data_warehouse.png           data.png
database_general.png        database_ref_arch.png        desktop.png
dev.png                     digital_health.png           directory.png
document_ai.png             document.png                 documentation.png
dynamic_tables.png          dynamic.png                  easily_on_board.png
easy_consolidate.png        easy_management.png          ecommerce_main.png
ecommerce_vector.png        economies_of_scale.png       edit.png
education_k_12_main.png     education_k_12_vector.png    eliminate_complexity.png
eliminate_delays_and_complexity.png  email.png            embedded_analytics.png
enterprise.png              event.png                    exernal.png
expand.png                  external_alt.png             external_main.png
external_tables.png         failover_group.png           faster_insights.png
federal.png                 file.png                     fin_tech.png
finance_option.png          finance.png                  flag.png
flexibility.png             free_trial.png               fulfilment.png
function.png                gambling.png                 gaming.png
gcs.png                     generic_file.png             geospatial_analytics.png
group_sales.png             hadoop_replacement.png       hadoop.png
happy_hour.png              hardware_semiconductors.png  high_availability.png
higher_education.png        hybrid_tables.png            hybrid.png
iceberg_tables.png          iceberg.png                  idea.png
image.png                   industry_general.png         industry_industry.png
information.png             instant_elasticity.png       insurance.png
integrated_data.png         integrity.png                interactive_tables.png
interactive_warehouse.png   investments.png              iot.png
it.png                      javascript.png               json_general.png
json_ref_arch.png           kafka_connectors.png         laptop.png
launch.png                  life_science.png             location.png
log.png                     make_each_other_the_best.png management.png
masking.png                 materialized.png             media_platforms_main.png
media_platforms_vector.png  media_publishers.png         metadata.png
microsoft_azure_blob.png    mining.png                   mobile.png
multimedia_assets.png       network.png                  no.png
on_demand.png               operating_snowflake.png      optimize_composed_2.png
optimize_composed.png       orgadmin.png                 own_it.png
parquet.png                 patient_data.png             pay_only_for_what_you_use.png
payer.png                   performance_scale.png        pharma_main.png
pharma_vector.png           pipe.png                     play.png
policy.png                  pricing.png                  private_data_exchange.png
process_general_s66.png     process_general_s67.png      processes.png
profit.png                  provider.png                 proxy.png
public_data_exchange.png    public.png                   put_customers_first.png
refresh.png                 results.png                  role.png
row_access.png              s3_data_protection.png       scalar.png
scale_expand_share.png      schema.png                   search_general_s66.png
search_general_s67.png      secure_data.png              secure.png
security_composed.png       security_image.png           securityadmin.png
self_service.png            semi_structured_data.png     server_composed.png
server_vector.png           services.png                 session.png
sharing.png                 simplify_data_pipelines.png  simplify_database_admin.png
single_source_of_truth.png  snowflake_copilot.png        snowflake_cortex.png
snowflake_database_general.png  snowflake_database_ref_arch.png  snowflake_databases.png
snowflake_horizon.png       snowflake_marketplace.png    snowflake_native_app.png
snowflake_trail.png         snowpark_containers.png      snowpark.png
social.png                  software_main.png            software_vector.png
speed_vector_2.png          speed_vector.png             sports.png
spreadsheet_2.png           spreadsheet.png              sql_composed.png
sql_vector.png              state_local.png              storage_and_compute.png
storage.png                 stored_procedure.png         storefront.png
stream.png                  streamlit_in_snowflake.png   structured_data.png
sysadmin.png                system.png                   table_alt.png
table_main.png              tag_general.png              tag_ref_arch.png
target.png                  task.png                     telecom.png
text.png                    think_big.png                time.png
tlog.png                    tools.png                    transactions.png
transport.png               unistore.png                 universal_search.png
unstructured_data.png       user_composed.png            user_defined_javascript.png
user_defined_python.png     user_defined_sql.png         user_defined_table.png
user_vector.png             useradmin.png                users_composed.png
users_vector.png            video_general.png            video_ref_arch.png
view.png                    virtual_warehouse.png        volume.png
web_app.png                 webinar.png                  window.png
workshop.png                world.png                    xls.png
xlw.png                     xml_general.png              xml_ref_arch.png
```

## 7. Icon Selection Algorithm

When generating an architecture diagram, the skill should select icons using this priority:

1. **Exact product match** (Section 2): If the component name matches a Snowflake product, use that icon.
2. **Component type match** (Section 3): Match the component to its architecture column category.
3. **Keyword search** (Search Keywords column): Match keywords from the component description against the search keywords.
4. **Industry match** (Section 5): For external systems, match by the solution's industry vertical.
5. **Filename similarity**: Search `assets/icons/` filenames for the closest match to the component name.
6. **Generic fallback**: Use `data.png` for data-related, `processes.png` for compute-related, `application.png` for app-related components.

## 8. Implementation Notes

### 8.1 Pre-computing Data URIs

Before generating HTML, the skill should:
1. Analyze the ISF JSON to determine which components will appear in the architecture
2. Map each component to an icon filename using the algorithm above
3. Read each required PNG file and convert to base64
4. Inject the data URIs into the HTML generation prompt as pre-computed variables

This avoids embedding all 270 icons (2.8 MB of base64) — only the ~10-20 icons
actually used in a given architecture are embedded.

### 8.2 Icon Display Size

Icons display at **32x32px** in component cards (via `.comp-icon` CSS).
The source PNGs are 400px, ensuring crisp rendering on all displays including Retina/HiDPI.

### 8.3 Governance Strip Icons

For the governance/compliance horizontal strip, use **24x24px** icons:

```css
.gov-icon {
  width: 24px;
  height: 24px;
  margin-bottom: 4px;
  opacity: 0.8;
}
```

### 8.4 Pipeline Step Icons

For numbered pipeline steps, use **28x28px** icons alongside the step number:

```css
.pipeline-icon {
  width: 28px;
  height: 28px;
  margin-right: 8px;
  opacity: 0.85;
}
```
