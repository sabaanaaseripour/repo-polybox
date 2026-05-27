# Facebook Ads Data Lineage

This document provides a comprehensive lineage diagram for the Facebook Ads data model, showing how data flows from source tables through staging and intermediate layers to final report cubes.

## Lineage Diagram

```mermaid
graph TB
    %% Source Tables (from Fivetran)
    subgraph "Source Layer - Fivetran Tables"
        SRC_BASIC_AD[(basic_ad)]
        SRC_ACTIONS[(basic_ad_actions)]
        SRC_ACTION_VALUES[(basic_ad_action_values)]
        SRC_ACCOUNT_HISTORY[(account_history)]
        SRC_CAMPAIGN_HISTORY[(campaign_history)]
        SRC_AD_SET_HISTORY[(ad_set_history)]
        SRC_AD_HISTORY[(ad_history)]
        SRC_CREATIVE_HISTORY[(creative_history)]
        SRC_URL_TAGS[(url_tag)]
        SRC_DEMO_COUNTRY[(demographics_country)]
        SRC_DEMO_COUNTRY_ACTIONS[(demographics_country_actions)]
        SRC_DEMO_REGION[(demographics_region)]
        SRC_DEMO_REGION_ACTIONS[(demographics_region_actions)]
    end

    %% Staging TMP Layer
    subgraph "Staging TMP Layer - Source Normalization"
        STG_TMP_BASIC_AD[stg_facebook_ads__basic_ad_tmp]
        STG_TMP_ACTIONS[stg_facebook_ads__basic_ad_actions_tmp]
        STG_TMP_ACTION_VALUES[stg_facebook_ads__basic_ad_action_values_tmp]
        STG_TMP_ACCOUNT[stg_facebook_ads__account_history_tmp]
        STG_TMP_CAMPAIGN[stg_facebook_ads__campaign_history_tmp]
        STG_TMP_AD_SET[stg_facebook_ads__ad_set_history_tmp]
        STG_TMP_AD[stg_facebook_ads__ad_history_tmp]
        STG_TMP_CREATIVE[stg_facebook_ads__creative_history_tmp]
        STG_TMP_DEMO_COUNTRY[stg_facebook_ads__demographics_country_tmp]
        STG_TMP_DEMO_COUNTRY_ACTIONS[stg_facebook_ads__demographics_country_actions_tmp]
        STG_TMP_DEMO_REGION[stg_facebook_ads__demographics_region_tmp]
        STG_TMP_DEMO_REGION_ACTIONS[stg_facebook_ads__demographics_region_actions_tmp]
    end

    %% Staging Layer
    subgraph "Staging Layer - Type Casting & Cleaning"
        STG_BASIC_AD[stg_facebook_ads__basic_ad]
        STG_ACTIONS[stg_facebook_ads__basic_ad_actions]
        STG_ACTION_VALUES[stg_facebook_ads__basic_ad_action_values]
        STG_ACCOUNT[stg_facebook_ads__account_history]
        STG_CAMPAIGN[stg_facebook_ads__campaign_history]
        STG_AD_SET[stg_facebook_ads__ad_set_history]
        STG_AD[stg_facebook_ads__ad_history]
        STG_CREATIVE[stg_facebook_ads__creative_history]
        STG_DEMO_COUNTRY[stg_facebook_ads__demographics_country]
        STG_DEMO_COUNTRY_ACTIONS[stg_facebook_ads__demographics_country_actions]
        STG_DEMO_REGION[stg_facebook_ads__demographics_region]
        STG_DEMO_REGION_ACTIONS[stg_facebook_ads__demographics_region_actions]
    end

    %% Intermediate Layer
    subgraph "Intermediate Layer - Business Logic"
        INT_CONVERSIONS[int_facebook_ads__conversions]
        INT_CREATIVE[int_facebook_ads__creative_history]
        URL_TAGS[facebook_ads__url_tags]
    end

    %% Report/Cube Layer
    subgraph "Report Layer - Final Cubes"
        RPT_AD[facebook_ads__ad_report]
        RPT_CAMPAIGN[facebook_ads__campaign_report]
        RPT_ACCOUNT[facebook_ads__account_report]
        RPT_CONVERSIONS[facebook_ads__conversions_report]
        RPT_COUNTRY[facebook_ads__country_report]
        RPT_REGION[facebook_ads__region_report]
        RPT_URL[facebook_ads__url_report]
        HIST_AD[facebook_ads__ad_history]
        HIST_CREATIVE[facebook_ads__creative_history]
    end

    %% Source to Staging TMP connections
    SRC_BASIC_AD --> STG_TMP_BASIC_AD
    SRC_ACTIONS --> STG_TMP_ACTIONS
    SRC_ACTION_VALUES --> STG_TMP_ACTION_VALUES
    SRC_ACCOUNT_HISTORY --> STG_TMP_ACCOUNT
    SRC_CAMPAIGN_HISTORY --> STG_TMP_CAMPAIGN
    SRC_AD_SET_HISTORY --> STG_TMP_AD_SET
    SRC_AD_HISTORY --> STG_TMP_AD
    SRC_CREATIVE_HISTORY --> STG_TMP_CREATIVE
    SRC_DEMO_COUNTRY --> STG_TMP_DEMO_COUNTRY
    SRC_DEMO_COUNTRY_ACTIONS --> STG_TMP_DEMO_COUNTRY_ACTIONS
    SRC_DEMO_REGION --> STG_TMP_DEMO_REGION
    SRC_DEMO_REGION_ACTIONS --> STG_TMP_DEMO_REGION_ACTIONS

    %% Staging TMP to Staging connections
    STG_TMP_BASIC_AD --> STG_BASIC_AD
    STG_TMP_ACTIONS --> STG_ACTIONS
    STG_TMP_ACTION_VALUES --> STG_ACTION_VALUES
    STG_TMP_ACCOUNT --> STG_ACCOUNT
    STG_TMP_CAMPAIGN --> STG_CAMPAIGN
    STG_TMP_AD_SET --> STG_AD_SET
    STG_TMP_AD --> STG_AD
    STG_TMP_CREATIVE --> STG_CREATIVE
    STG_TMP_DEMO_COUNTRY --> STG_DEMO_COUNTRY
    STG_TMP_DEMO_COUNTRY_ACTIONS --> STG_DEMO_COUNTRY_ACTIONS
    STG_TMP_DEMO_REGION --> STG_DEMO_REGION
    STG_TMP_DEMO_REGION_ACTIONS --> STG_DEMO_REGION_ACTIONS

    %% Staging to Intermediate connections
    STG_ACTIONS --> INT_CONVERSIONS
    STG_ACTION_VALUES --> INT_CONVERSIONS
    STG_CREATIVE --> INT_CREATIVE
    SRC_URL_TAGS --> URL_TAGS
    URL_TAGS --> INT_CREATIVE

    %% Staging and Intermediate to Report connections
    STG_BASIC_AD --> RPT_AD
    INT_CONVERSIONS --> RPT_AD
    STG_ACCOUNT --> RPT_AD
    STG_CAMPAIGN --> RPT_AD
    STG_AD_SET --> RPT_AD
    STG_AD --> RPT_AD

    STG_BASIC_AD --> RPT_CAMPAIGN
    INT_CONVERSIONS --> RPT_CAMPAIGN
    STG_ACCOUNT --> RPT_CAMPAIGN
    STG_CAMPAIGN --> RPT_CAMPAIGN
    STG_AD --> RPT_CAMPAIGN

    STG_BASIC_AD --> RPT_ACCOUNT
    INT_CONVERSIONS --> RPT_ACCOUNT
    STG_ACCOUNT --> RPT_ACCOUNT
    STG_CAMPAIGN --> RPT_ACCOUNT
    STG_AD --> RPT_ACCOUNT

    STG_ACTIONS --> RPT_CONVERSIONS
    STG_ACTION_VALUES --> RPT_CONVERSIONS

    STG_ACCOUNT --> RPT_COUNTRY
    STG_DEMO_COUNTRY --> RPT_COUNTRY
    STG_DEMO_COUNTRY_ACTIONS --> RPT_COUNTRY

    STG_ACCOUNT --> RPT_REGION
    STG_DEMO_REGION --> RPT_REGION
    STG_DEMO_REGION_ACTIONS --> RPT_REGION

    STG_BASIC_AD --> RPT_URL
    STG_AD --> RPT_URL
    INT_CREATIVE --> RPT_URL

    STG_AD --> HIST_AD

    INT_CREATIVE --> HIST_CREATIVE

    %% Styling
    classDef sourceStyle fill:#e1f5ff,stroke:#0288d1,stroke-width:2px
    classDef tmpStyle fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef stagingStyle fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef intermediateStyle fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    classDef reportStyle fill:#ffe0b2,stroke:#e65100,stroke-width:3px

    class SRC_BASIC_AD,SRC_ACTIONS,SRC_ACTION_VALUES,SRC_ACCOUNT_HISTORY,SRC_CAMPAIGN_HISTORY,SRC_AD_SET_HISTORY,SRC_AD_HISTORY,SRC_CREATIVE_HISTORY,SRC_URL_TAGS,SRC_DEMO_COUNTRY,SRC_DEMO_COUNTRY_ACTIONS,SRC_DEMO_REGION,SRC_DEMO_REGION_ACTIONS sourceStyle
    class STG_TMP_BASIC_AD,STG_TMP_ACTIONS,STG_TMP_ACTION_VALUES,STG_TMP_ACCOUNT,STG_TMP_CAMPAIGN,STG_TMP_AD_SET,STG_TMP_AD,STG_TMP_CREATIVE,STG_TMP_DEMO_COUNTRY,STG_TMP_DEMO_COUNTRY_ACTIONS,STG_TMP_DEMO_REGION,STG_TMP_DEMO_REGION_ACTIONS tmpStyle
    class STG_BASIC_AD,STG_ACTIONS,STG_ACTION_VALUES,STG_ACCOUNT,STG_CAMPAIGN,STG_AD_SET,STG_AD,STG_CREATIVE,STG_DEMO_COUNTRY,STG_DEMO_COUNTRY_ACTIONS,STG_DEMO_REGION,STG_DEMO_REGION_ACTIONS stagingStyle
    class INT_CONVERSIONS,INT_CREATIVE,URL_TAGS intermediateStyle
    class RPT_AD,RPT_CAMPAIGN,RPT_ACCOUNT,RPT_CONVERSIONS,RPT_COUNTRY,RPT_REGION,RPT_URL,HIST_AD,HIST_CREATIVE reportStyle
```

## Layer Descriptions

### Source Layer - Fivetran Tables
Raw data tables synced from Facebook Ads API via Fivetran. These tables contain unprocessed advertising data:

- **basic_ad**: Core ad performance metrics (impressions, clicks, spend)
- **basic_ad_actions**: Detailed action/conversion metrics by action type
- **basic_ad_action_values**: Conversion values for each action type
- **account_history**: Account-level configuration and metadata (SCD Type 2)
- **campaign_history**: Campaign configuration and settings (SCD Type 2)
- **ad_set_history**: Ad set configuration (SCD Type 2)
- **ad_history**: Individual ad configuration (SCD Type 2)
- **creative_history**: Creative details including links and templates (SCD Type 2)
- **url_tag**: UTM parameters extracted from creative URLs
- **demographics_country**: Performance metrics by country
- **demographics_country_actions**: Country-level action metrics
- **demographics_region**: Performance metrics by region
- **demographics_region_actions**: Region-level action metrics

### Staging TMP Layer - Source Normalization
Adds metadata columns (source, report_id, organisation_slug, service) and handles multi-schema union operations:

- Iterates through all Facebook Ads schemas in security context
- Adds standardized metadata columns for multi-tenancy
- Performs UNION ALL across multiple client schemas
- Handles schema existence checks

### Staging Layer - Type Casting & Cleaning
Transforms raw data with proper type casting and basic cleaning:

- Casts IDs to appropriate data types (BIGINT for ad_id, account_id)
- Converts dates to TIMESTAMP
- Renames columns to standard naming conventions
- Handles null values and coalesces fields
- Filters for most recent records in history tables (is_most_recent_record = true)

### Intermediate Layer - Business Logic
Applies business rules and complex transformations:

- **int_facebook_ads__conversions**: Aggregates conversion metrics by configured action types (e.g., omni_purchase), joins actions and action_values
- **int_facebook_ads__creative_history**: Extracts and parses URL parameters (UTM tags), combines creative metadata with URL tracking data
- **facebook_ads__url_tags**: Normalizes URL tag data from creative links

### Report Layer - Final Cubes
Production-ready cubes for analytics and reporting:

#### Core Performance Reports
- **facebook_ads__ad_report**: Ad-level performance with conversions, joins all hierarchy levels
- **facebook_ads__campaign_report**: Campaign-level aggregated metrics with budget information
- **facebook_ads__account_report**: Account-level performance overview

#### Specialized Reports
- **facebook_ads__conversions_report**: Detailed breakdown of all conversion types
- **facebook_ads__country_report**: Geographic performance by country
- **facebook_ads__region_report**: Geographic performance by region  
- **facebook_ads__url_report**: Performance by destination URL and UTM parameters

#### Historical Snapshots
- **facebook_ads__ad_history**: Point-in-time ad configuration
- **facebook_ads__creative_history**: Point-in-time creative details with parsed URLs

## Key Data Transformations

### Multi-Tenancy Pattern
Each staging TMP layer handles multiple client schemas:
```jinja
{% for schema in COMPILE_CONTEXT.security_context.schemas.facebook_ads %}
  SELECT *, '{{ schema }}' AS source_relation
  FROM `{{ schema }}`.basic_ad
  {% if not loop.last %} UNION ALL 
{% endfor %}
```

### SCD Type 2 Filtering
History tables maintain full history but reports typically filter to current state:
```sql
WHERE is_most_recent_record = true
```

### Conversion Aggregation
Conversions are filtered and aggregated based on configured action types:
```jinja
{% set facebook_ads__conversion_action_types = [
  { "name": "omni_purchase" }
] %}
```

### URL Parameter Extraction
UTM parameters are extracted from creative URLs using regex:
```sql
regexp_extract(url_field, 'utm_source=([^&]+)', 1)
```

## Cube Features

### Pre-Aggregations
Major report cubes include pre-aggregations for performance:
- Daily granularity time-based rollups
- Indexed by primary dimensions (ad_id, campaign_id)
- 24-hour refresh cycle

### Calculated Measures
Reports include standard advertising metrics:
- **CTR**: Click-through rate (clicks / impressions)
- **CPC**: Cost per click (spend / clicks)
- **CPM**: Cost per thousand impressions
- **CPA**: Cost per acquisition (spend / conversions)
- **CVR**: Conversion rate (conversions / clicks)
- **ROAS**: Return on ad spend (conversion_value / spend)
- **AOV**: Average order value (conversion_value / conversions)

## Usage Notes

1. **Source Data**: All source tables are managed by Fivetran and should not be modified directly
2. **Multi-Tenancy**: The model supports multiple client schemas through the security context
3. **Metadata Columns**: All cubes include source, report_id, organisation_slug, and service dimensions
4. **Refresh Frequency**: Report cubes refresh every 4 hours, pre-aggregations every 24 hours
5. **History Tables**: Use SCD Type 2 pattern - filter by `is_most_recent_record` for current state
6. **Conversion Configuration**: Modify conversion action types in intermediate layer to track different events
