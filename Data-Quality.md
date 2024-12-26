* Microsoft Purview Data Quality evaluates data quality using no-code/low-code rules, including out-of-the-box (OOB) rules and AI-generated rules. These rules are applied at the column level and aggregated to provide scores at the levels of data assets, data products, and governance domains.
* Microsoft Purview Data Quality also incorporates AI-powered data profiling capabilities, recommending columns for profiling while allowing human intervention to refine these recommendations.

### Data Quality Lifecycle
1. Assign users(s) data quality steward permissions in Unified Catalog to use all data quality features.
2. Register and scan a data source in your Microsoft Purview Data Map.
3. Add your data asset to a data product
4. Set up a data source connection to prepare your source for data quality assessment
5. Configure and run data profiling for an asset in your data source.
   When profiling is complete, browse the results for each column in the data asset to understand your data's current structure and state.
6. Set up data quality rules based on the profiling results, and apply them to your data asset.
7. Configure and run a data quality scan on a data product to assess the quality of all supported assets in the data product.
8. Review your scan results to evaluate your data product's current data quality.
9. Repeat steps 5-8 periodically over your data asset's life cycle to ensure it's maintaining quality.
10. Continually monitor your data quality
    Review data quality actions to identify and resolve problems.
    Set data quality notifications to alert you to quality issues.