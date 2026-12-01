# dbt_snapchat_ads v1.4.1

[PR #60](https://github.com/fivetran/dbt_snapchat_ads/pull/60) includes the following updates:

## Schema/Data Change
**1 total change • 0 possible breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| [stg_snapchat_ads__ad_hourly_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.stg_snapchat_ads__ad_hourly_report)<br>[stg_snapchat_ads__ad_squad_hourly_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.stg_snapchat_ads__ad_squad_hourly_report)<br>[stg_snapchat_ads__campaign_hourly_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.stg_snapchat_ads__campaign_hourly_report)<br>[stg_snapchat_ads__campaign_geo_country_daily_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.stg_snapchat_ads__campaign_geo_country_daily_report)<br>[stg_snapchat_ads__campaign_geo_region_daily_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.stg_snapchat_ads__campaign_geo_region_daily_report) | Changed field/model | `screen_time`, `view_time`, and `attachment_total_view_time` divided their source millisecond fields by 1,000,000. | `screen_time`, `view_time`, and `attachment_total_view_time` divide their source millisecond fields by 1,000. | Values are 1,000 times larger than in previous versions. The models now return seconds as documented. |

## Contributors
- [@porkedchop](https://github.com/porkedchop) ([PR #55](https://github.com/fivetran/dbt_snapchat_ads/pull/55)) — Bishop Kammeraad: Reported and fixed the millisecond-to-second conversion in the five report staging models.

# dbt_snapchat_ads v1.4.0

[PR #58](https://github.com/fivetran/dbt_snapchat_ads/pull/58) includes the following updates:

## Feature Update
- **Breaking change**: Raises the minimum dbt version to 1.10.0.
- Adds `dbt_utils.unique_combination_of_columns` tests to staging and end models. If a test fails, please [open an issue](https://github.com/fivetran/dbt_snapchat_ads/issues/new/choose).

# dbt_snapchat_ads v1.3.1

[PR #53](https://github.com/fivetran/dbt_snapchat_ads/pull/53) includes the following updates:

## Feature Updates
- Adds DuckDB as a supported destination.


# dbt_snapchat_ads v1.3.0

[PR #50](https://github.com/fivetran/dbt_snapchat_ads/pull/50) includes the following updates:

## Schema/Data Changes (--full-refresh required after upgrading)
**1 total change • 1 possible breaking change**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| All models | `source_relation` column (when using a single Snapchat Ads schema) | Empty string (`''`) | `<database>.<schema>` |  |

## Feature Updates
- Introduces the new (recommended) `snapchat_ads_sources` variable for more robust union data configuration. The old `snapchat_ads_union_schemas` and `snapchat_ads_union_databases` variables will still be supported. See the [README](https://github.com/fivetran/dbt_snapchat_ads/tree/main#define-database-and-schema-variables) for specific details.

## Under the Hood
- Adds the `fivetran_using_source_casing` variable for case-sensitive destination support. When enabled, downstream transformations respect source casing to ensure consistent results. See the [Additional Configurations](https://github.com/fivetran/dbt_snapchat_ads/#source-casing-for-case-sensitive-destinations) section of the README for details.
- Introduces `fivetran_utils.partition_by_source_relation` to conditionally include `source_relation` in partition clauses only when multiple sources are configured.

# dbt_snapchat_ads v1.2.0

[PR #45](https://github.com/fivetran/dbt_snapchat_ads/pull/45) includes the following updates:

## Documentation
- Updates README with standardized Fivetran formatting.

## Under the Hood
- In the `quickstart.yml` file:
  - Adds `supported_vars` for Quickstart UI customization.

# dbt_snapchat_ads v1.1.0

[PR #44](https://github.com/fivetran/dbt_snapchat_ads/pull/44) includes the following updates:

## Features
  - Increases the required dbt version upper limit to v3.0.0

# dbt_snapchat_ads v1.0.0

[PR #41](https://github.com/fivetran/dbt_snapchat_ads/pull/41) includes the following updates:

## Breaking Changes

### Source Package Consolidation
- Removed the dependency on the `fivetran/snapchat_ads_source` package.
  - All functionality from the source package has been merged into this transformation package for improved maintainability and clarity.
  - If you reference `fivetran/snapchat_ads_source` in your `packages.yml`, you must remove this dependency to avoid conflicts.
  - Any source overrides referencing the `fivetran/snapchat_ads_source` package will also need to be removed or updated to reference this package.
  - Update any snapchat_ads_source-scoped variables to be scoped to only under this package. See the [README](https://github.com/fivetran/dbt_snapchat_ads/blob/main/README.md) for how to configure the build schema of staging models.
- As part of the consolidation, vars are no longer used to reference staging models, and only sources are represented by vars. Staging models are now referenced directly with `ref()` in downstream models.

### dbt Fusion Compatibility Updates
- Updated package to maintain compatibility with dbt-core versions both before and after v1.10.6, which introduced a breaking change to multi-argument test syntax (e.g., `unique_combination_of_columns`).
- Temporarily removed unsupported tests to avoid errors and ensure smoother upgrades across different dbt-core versions. These tests will be reintroduced once a safe migration path is available.
  - Removed all `dbt_utils.unique_combination_of_columns` tests.
  - Moved `loaded_at_field: _fivetran_synced` under the `config:` block in `src_snapchat_ads.yml`.

## Under the Hood
- Updated conditions in `.github/workflows/auto-release.yml`.
- Added `.github/workflows/generate-docs.yml`.

# dbt_snapchat_ads v0.10.0

[PR #37](https://github.com/fivetran/dbt_snapchat_ads/pull/37) includes the following updates:

## Breaking Change for dbt Core < 1.9.6
> *Note: This is not relevant to Fivetran Quickstart users.*

Migrated `freshness` from a top-level source property to a source `config` in alignment with [recent updates](https://github.com/dbt-labs/dbt-core/issues/11506) from dbt Core ([Source PR #28](https://github.com/fivetran/dbt_snapchat_ads_source/pull/28)). This will resolve the following deprecation warning that users running dbt >= 1.9.6 may have received:

```
[WARNING]: Deprecated functionality
Found `freshness` as a top-level property of `snapchat_ads` in file
`models/src_snapchat_ads.yml`. The `freshness` top-level property should be moved
into the `config` of `snapchat_ads`.
```

**IMPORTANT:** Users running dbt Core < 1.9.6 will not be able to utilize freshness tests in this release or any subsequent releases, as older versions of dbt will not recognize freshness as a source `config` and therefore not run the tests.

If you are using dbt Core < 1.9.6 and want to continue running Snapchat Ads freshness tests, please elect **one** of the following options:
  1. (Recommended) Upgrade to dbt Core >= 1.9.6
  2. Do not upgrade your installed version of the `snapchat_ads` package. Pin your dependency on v0.9.1 in your `packages.yml` file.
  3. Utilize a dbt [override](https://docs.getdbt.com/reference/resource-properties/overrides) to overwrite the package's `snapchat_ads` source and apply freshness via the [old](https://github.com/fivetran/dbt_snapchat_ads_source/blob/v0.8.0/models/src_snapchat.yml#L10-L12) top-level property route. This will require you to copy and paste the entirety of the `src_snapchat_ads.yml` [file](https://github.com/fivetran/dbt_snapchat_ads_source/blob/v0.8.0/models/src_snapchat.yml#L4-L479) and add an `overrides: snapchat_ads_source` property.

# dbt_snapchat_ads v0.9.1
This release introduces the following updates:

## Under the Hood
- Prepends `materialized` configs in the package's `dbt_project.yml` file with `+` to improve compatibility with the newer versions of dbt-core starting with v1.10.0. ([PR #35](https://github.com/fivetran/dbt_snapchat_ads/pull/35))
- Updates the package maintainer pull request template. ([PR #36](https://github.com/fivetran/dbt_snapchat_ads/pull/36))

## Contributors
- [@b-per](https://github.com/b-per) ([PR #35](https://github.com/fivetran/dbt_snapchat_ads/pull/35))

# dbt_snapchat_ads v0.9.0
[PR #34](https://github.com/fivetran/dbt_snapchat_ads/pull/34) introduces the following updates:

## Schema Updates

**7 total changes • 0 breaking changes**
| **Data Model** | **Change type** | **Old name** | **New name** | **Notes** |
| ---------------- | --------------- | ------------ | ------------ | --------- |
| [snapchat_ads__campaign_country_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.snapchat_ads__campaign_country_report) | New Transforms Model |   |   |  Each record represents the daily performance of a Snapchat campaign per country.  |
| [snapchat_ads__campaign_region_report]((https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads.snapchat_ads__campaign_region_report)) | New Transforms Model |   |   |  Each record represents the daily performance of a Snapchat campaign per region.  |
| [stg_snapchat_ads__campaign_geo_country_daily_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads_source.stg_snapchat_ads__campaign_geo_country_daily_report) | New Staging Model |   |   |  Uses `campaign_geo_country_daily_report` source table  |
| [stg_snapchat_ads__campaign_geo_region_daily_report](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads_source.stg_snapchat_ads__campaign_geo_region_daily_report) | New Staging Model |   |   |  Uses `campaign_geo_region_daily_report` source table  |
| [stg_snapchat_ads__campaign_geo_country_daily_report_tmp](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads_source.stg_snapchat_ads__campaign_geo_country_daily_report_tmp) | New Temp Model |   |   |  Uses `campaign_geo_country_daily_report` source table  |
| [stg_snapchat_ads__campaign_geo_region_daily_report_tmp](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads_source.stg_snapchat_ads__campaign_geo_region_daily_report_tmp) | New Temp Model |   |   |  Uses `campaign_geo_region_daily_report` source table  |
| [stg_snapchat_ads__campaign_history](https://fivetran.github.io/dbt_snapchat_ads/#!/model/model.snapchat_ads_source.stg_snapchat_ads__campaign_history) | New Columns | | `daily_budget_micro`, `start_time`, `end_time`, `lifetime_spend_cap_micro`, `status`, `objective` |  |

Please note that these are disabled by default for dbt Core users. To enable them, add the following configuration to your root `dbt_project.yml` file. For more information on how to configure this, refer to the [README](https://github.com/fivetran/dbt_snapchat_ads/tree/main?tab=readme-ov-file#enabling-models-that-are-disabled-by-default).

```yml
vars:
    snapchat_ads__using_campaign_country_report: true # Necessary for the snapchat_ads__campaign_country_report model. False by default. Requires the campaign_geo_country_daily_report source table
    snapchat_ads__using_campaign_region_report: true # Necessary for the snapchat_ads__campaign_region_report model. False by default. Requires the campaign_geo_region_daily_report source table
```

## Feature Updates
- Introduced the following variables for each respective new transformation model in order to pass through additional metrics from their corresponding source tables:
  - `snapchat_ads__campaign_daily_country_report_passthrough_metrics`
  - `snapchat_ads__campaign_daily_region_report_passthrough_metrics`
For more information on how to configure this, refer to the [README](https://github.com/fivetran/dbt_snapchat_ads/tree/main?tab=readme-ov-file#passing-through-additional-metrics).

## Documentation Updates
- Updated field descriptions to make more accurate.

# dbt_snapchat_ads v0.8.0
This release introduces the following updates:

## Breaking Changes
- Adds ad squad and campaign details to the `snapchat_ads__ad_report` model, so that they can eventually be incorporated in the `dbt_ad_reporting` package for the `ad_reporting__ad_report` model. Fields added are included below. ([#33](https://github.com/fivetran/dbt_snapchat_ads/pull/33))
  - `ad_squad_id`
  - `ad_squad_name`
  - `campaign_id`
  - `campaign_name`

## Under The Hood
- Updated the tests to include `ad_squad_id` and `campaign_id` in `snapchat.yml` for `snapchat_ads__ad_report` and `snapchat_ads__url_report` to more closely align with other ad reporting packages. ([#33](https://github.com/fivetran/dbt_snapchat_ads/pull/33))
- Added integrity test to ensure the `snapchat_ads__ad_report` maintains the same row grain count for `ad_id` and `date_day` betweens the source and end models. ([#33](https://github.com/fivetran/dbt_snapchat_ads/pull/33)) 
- Updated validation tests in the `integration_tests` folder to check for discrepancies between `conversions` and `conversions_value`. ([#33](https://github.com/fivetran/dbt_snapchat_ads/pull/33)) 

## Documentation
- Added Quickstart model counts to README. ([#30](https://github.com/fivetran/dbt_snapchat_ads/pull/30))
- Corrected references to connectors and connections in the README. ([#30](https://github.com/fivetran/dbt_snapchat_ads/pull/30))
- Updated `snapchat.yml` with new above field additions. ([#33](https://github.com/fivetran/dbt_snapchat_ads/pull/33))

## Contributors
- [@JeremyDOwens](https://github.com/JeremyDOwens) ([#32](https://github.com/fivetran/dbt_snapchat_ads/pull/32))

# dbt_snapchat_ads v0.7.0
[PR #28](https://github.com/fivetran/dbt_snapchat_ads/pull/28) includes the following **BREAKING CHANGE** updates:

## Feature Updates: Conversion Support
We have added more robust support for conversions in our data models by doing the following:

- Added a `conversion_purchases_value` field to each `_report` end model, representing the value of conversions that occurred on each day for each account,  ad, ad squad, campaign and url in your Ad Account's currency.
- Introduced the `snapchat_ads_conversion_fields` variable to configure which conversion fields (reflecting the total number of conversions) to include in each end model.
  - By default, `snapchat_ads_conversion_fields` will include the most commonly used conversion field, `conversion_purchases`. See [README](https://github.com/fivetran/dbt_snapchat_ads/tree/main?tab=readme-ov-file#configuring-conversion-fields) for details on how to configure this variable to include other conversion events.
  - The individual conversion fields specified by `snapchat_ads_conversion_fields` are summed together into a `total_conversions` field in each end model as well.
> **IMPORTANT**: The above new field additions are **breaking changes** for users who were not already bringing in conversion fields via passthrough columns.

## Documentation Update 
- Documented how to use the new `snapchat_ads__conversion_fields` variable [here](https://github.com/fivetran/dbt_snapchat_ads/tree/main?tab=readme-ov-file#configuring-conversion-fields).
- Documented new default conversion fields in yml.

## Under the Hood
- Added a new [version](https://github.com/fivetran/dbt_snapchat_ads/blob/main/macros/snapchat_ads_persist_pass_through_columns.sql) of the `persist_pass_through_columns()` [macro](https://github.com/fivetran/dbt_fivetran_utils/blob/v0.4.10/macros/persist_pass_through_columns.sql) in which we can include `coalesces` and properly check between conversion field values and the existing passthrough column.
- Added data validation tests to verify this release.

## Contributors
- [Seer Interactive](https://www.seerinteractive.com/?utm_campaign=Fivetran%20%7C%20Models&utm_source=Fivetran&utm_medium=Fivetran%20Documentation)

# dbt_snapchat_ads v0.6.2
## Bug Fixes
- Adjust the severity of the `ad_account_id` test in `snapchat_ads__account_report` to `warn`. This is required since Snapchat can hard-delete records from the history tables, but not from the reporting tables. This ensures that accurate statistics are being reported and production pipelines aren't failing. ([PR #20](https://github.com/fivetran/dbt_snapchat_ads/pull/20))
  - Documents the above decision in the [DECISIONLOG.md](https://github.com/fivetran/dbt_snapchat_ads/blob/main/DECISIONLOG.md).

## Under the Hood
- Updated the repo-maintainer PR template to our most up-to-date format ([PR #24](https://github.com/fivetran/dbt_snapchat_ads/pull/24)).

## Contributors
- [@bthomson22](https://github.com/bthomson22) ([PR #20](https://github.com/fivetran/dbt_snapchat_ads/pull/20))

# dbt_snapchat_ads v0.6.1
[PR #22](https://github.com/fivetran/dbt_snapchat_ads/pull/22) includes the following updates:
## Bug Fixes
- This package now leverages the new `snapchat_ads_extract_url_parameter()` macro for use in parsing out url parameters. This was added to create special logic for Databricks instances not supported by `dbt_utils.get_url_parameter()`.
  - This macro will be replaced with the `fivetran_utils.extract_url_parameter()` macro in the next breaking change of this package.
## Under the Hood
- Included auto-releaser GitHub Actions workflow to automate future releases.

# dbt_snapchat_ads v0.6.0
[PR #19](https://github.com/fivetran/dbt_snapchat_ads/pull/19) includes the following updates:
## Feature update 🎉
- Unioning capability! This adds the ability to union source data from multiple snapchat_ads connectors. Refer to the [Union Multiple Connectors README section](https://github.com/fivetran/dbt_snapchat_ads/blob/main/README.md#union-multiple-connectors) for more details.

## Under the hood 🚘
- In the source package, updated tmp models to union source data using the `fivetran_utils.union_data` macro. 
- To distinguish which source each field comes from, added `source_relation` column in each staging and downstream model and applied the `fivetran_utils.source_relation` macro.
  - The `source_relation` column is included in all joins in the transform package. 
- Updated tests to account for the new `source_relation` column.

[PR #15](https://github.com/fivetran/dbt_snapchat_ads/pull/15) includes the following updates:
- Incorporated the new `fivetran_utils.drop_schemas_automation` macro into the end of each Buildkite integration test job.
- Updated the pull request [templates](/.github). 

# dbt_snapchat_ads v0.5.1
## Bug Fixes
- Add missing columns ad_squad_id, ad_squad_name, campaign_id and campaign_name to `url_report` that were previously available in the <0.3.1 version of this package. ([#14](https://github.com/fivetran/dbt_snapchat_ads/pull/14))

## Contributors
- [@dumkydewilde](https://github.com/dumkydewilde) ([#14](https://github.com/fivetran/dbt_snapchat_ads/pull/14))
# dbt_snapchat_ads v0.5.0

## 🚨 Breaking Changes 🚨:
[PR #12](https://github.com/fivetran/dbt_snapchat_ads/pull/12) includes the following breaking changes:
- Dispatch update for dbt-utils to dbt-core cross-db macros migration. Specifically `{{ dbt_utils.<macro> }}` have been updated to `{{ dbt.<macro> }}` for the below macros:
    - `any_value`
    - `bool_or`
    - `cast_bool_to_text`
    - `concat`
    - `date_trunc`
    - `dateadd`
    - `datediff`
    - `escape_single_quotes`
    - `except`
    - `hash`
    - `intersect`
    - `last_day`
    - `length`
    - `listagg`
    - `position`
    - `replace`
    - `right`
    - `safe_cast`
    - `split_part`
    - `string_literal`
    - `type_bigint`
    - `type_float`
    - `type_int`
    - `type_numeric`
    - `type_string`
    - `type_timestamp`
    - `array_append`
    - `array_concat`
    - `array_construct`
- For `current_timestamp` and `current_timestamp_in_utc` macros, the dispatch AND the macro names have been updated to the below, respectively:
    - `dbt.current_timestamp_backcompat`
    - `dbt.current_timestamp_in_utc_backcompat`
- Dependencies on `fivetran/fivetran_utils` have been upgraded, previously `[">=0.3.0", "<0.4.0"]` now `[">=0.4.0", "<0.5.0"]`.

## 🎉 Features 🎉
- For use in the [dbt_ad_reporting package](https://github.com/fivetran/dbt_ad_reporting), users can now allow records having nulls in url fields to be included in the `ad_reporting__url_report` model. See the [dbt_ad_reporting README](https://github.com/fivetran/dbt_ad_reporting) for more details [#13](https://github.com/fivetran/dbt_snapchat_ads/pull/13).

## 🚘 Under the Hood 🚘
- Disabled the `not_null` test for `snapchat_ads__url_report` when null urls are allowed [#13](https://github.com/fivetran/dbt_snapchat_ads/pull/13).

# dbt_snapchat_ads v0.4.0
PR [#11](https://github.com/fivetran/dbt_snapchat_ads/pull/11) applies the Ad Reporting V2 updates:

## 🚨 Breaking Changes 🚨
- Changes `snapchat_schema` and `snapchat_database` variable names to `snapchat_ads_schema` and `snapchat_ads_database` 
- Updates model names to prefix with `snapchat_ads` and removes the `ad_adapter` model and dependencies on it
## 🎉 Feature Enhancements 🎉

- Addition of the following new end models. These models were added to provide further flexibility and ensure greater accuracy of your Snapchat Ads reporting. Additionally, these new end models will be leveraged in the respective downstream [dbt_ad_reporting](https://github.com/fivetran/dbt_ad_reporting) models.
  - `snapchat_ads__ads_report`
    - Each record in this table represents the daily performance at the ads level.
  - `snapchat_ads__creative_report`
    - Each record in this table represents the daily performance at the campaign level.
  - `snapchat_ads__url_report`
    - Each record in this table represents the daily performance at the url level.

- Applies README standardization updates
- Introduces the identifier variable for all source models
- Casts all timestamp fields using dbt_utils.type_timestamp() and rounds all monetary fields
- Inclusion of passthrough metrics:
  - `snapchat_ads__ad_hourly_passthrough_metrics`
  - `snapchat_ads__ad_squad_hourly_passthrough_metrics`
  - `snapchat_ads__campaign_hourly_report_passthrough_metrics`
> This applies to all passthrough columns within the `dbt_snapchat_ads_source` package and not just the `snapchat_ads__ad_hourly_passthrough_metrics` example.
```yml
vars:
  snapchat_ads__ad_hourly_passthrough_metrics:
    - name: "my_field_to_include" # Required: Name of the field within the source.
      alias: "field_alias" # Optional: If you wish to alias the field within the staging model.
```
- Add enable configs for this specific ad platform, for use in the Ad Reporting rollup package 

# dbt_snapchat_ads v0.3.1
🎉 Fix creative_id bug [issue]](https://github.com/fivetran/dbt_snapchat_ads/issues/8) 🎉

- Removed `creative_id` from the ad adapter model. Previously we brought in `creative_id` into the ad adapter model, but snapchat metrics only deliver at the `ad_id` level and ads may have more than one creative. Therefore this potentially over-attributed metrics to a creative and caused duplicates for metrics like spend and impression. 

# dbt_snapchat_ads v0.3.0
🎉 dbt v1.0.0 Compatibility 🎉
## 🚨 Breaking Changes 🚨
- Adjusts the `require-dbt-version` to now be within the range [">=1.0.0", "<2.0.0"]. Additionally, the package has been updated for dbt v1.0.0 compatibility. If you are using a dbt version <1.0.0, you will need to upgrade in order to leverage the latest version of the package.
  - For help upgrading your package, I recommend reviewing this GitHub repo's Release Notes on what changes have been implemented since your last upgrade.
  - For help upgrading your dbt project to dbt v1.0.0, I recommend reviewing dbt-labs [upgrading to 1.0.0 docs](https://docs.getdbt.com/docs/guides/migration-guide/upgrading-to-1-0-0) for more details on what changes must be made.
- Upgrades the package dependency to refer to the latest `dbt_snapchat_ads_source`. Additionally, the latest `dbt_snapchat_ads_source` package has a dependency on the latest `dbt_fivetran_utils`. Further, the latest `dbt_fivetran_utils` package also has a dependency on `dbt_utils` [">=0.8.0", "<0.9.0"].
  - Please note, if you are installing a version of `dbt_utils` in your `packages.yml` that is not in the range above then you will encounter a package dependency error.

# dbt_snapchat_ads v0.1.0 -> v0.2.0
Refer to the relevant release notes on the Github repository for specific details for the previous releases. Thank you!
