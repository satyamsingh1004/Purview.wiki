Microsoft Purview is a unified data-governance service that helps you manage and govern your on-premises, multicloud, and software-as-a-service (SaaS) data.

* Data governance solutions
* Data security solutions
* Data compliance solutions

Features:
* Automated data discovery.
* Sensitive data classification.
* End-to-end data lineage.

Your data sources remain in place, but a copy of the metadata for the source is added to Microsoft Purview.

Microsoft Purview Data Map:
you can map your existing data stores into groups and hierarchies. The data map can scan your data stores and gather metadata such as schemas and data types. It can also identify sensitive data types so that you can keep track of them in your data estate.

Microsoft Purview Data Catalog:
The data catalog allows your users to browse the metadata stored in the data map.

Microsoft Purview Data Estate Insights:
 Data stewardship
 Catalog adoption
 Asset insights
 Scan insights
 Glossary insights
 Classification insights
 Sensitivity insights

The data map is the foundational platform for Microsoft Purview. The data map consists of the following.
Data assets
Data lineage
Data classifications
Business context

The Microsoft Purview governance portal comes with existing system scan rule sets that you can select when you create a new scan rule. You can also specify a custom scan rule set.

 During the configuration of a scan set, you can specify classification rules to apply during the scan that also serve as metadata. The classification rules fall under five major categories:
Government: Attributes such as government identity cards, driver license numbers, and passport numbers.
Financial: Attributes such as bank account numbers or credit card numbers.
Personal: Personal information such as a person's age, date of birth, email address, and phone number.
Security: Attributes like passwords that can be stored.
Miscellaneous: Attributes not included in the other categories.

After you register a data source, you can enrich its metadata. With proper access, you can annotate a data source by providing descriptions, ratings, tags, glossary terms, identifying experts, or other metadata for requesting data-source access. 

Discovering and understanding data sources and their use is the primary purpose of registering the sources.
You can use the data catalog discovery experience to quickly find data that matches your needs.

Users can contribute to the catalog by tagging, documenting, and annotating data sources that have already been registered.

Microsoft Purview can scan and automatically classify data in files and tables. 

Permissions:
Purview Data Reader role
Purview Data Curator role
Purview Data Source Administrator role

Microsoft Purview is a comprehensive set of integrated data security, data governance, and data compliance solutions 

 Microsoft Purview offers a comprehensive approach to data security by integrating information protection, data loss prevention, and insider risk management to enable organization to secure data across its lifecycle, wherever it lives.

Microsoft Purview includes many built-in sensitive information types based on patterns that are defined by a regular expression (regex) or a function.
Examples include:
Credit card numbers
Passport or identification numbers
Bank account numbers
Health service numbers

Data classification in Microsoft Purview also supports the ability to create custom sensitive information types to address organization-specific requirements. For example, an organization may need to create sensitive information types to represent employee IDs or project numbers.

Also supported is exact data match (EDM) classification. EDM-based classification enables you to create custom sensitive information types that refer to exact values in a database of sensitive information. In the Microsoft Purview portal sensitive information types are referred to as EDM classifiers.

Trainable classifiers
Trainable classifiers use artificial intelligence and machine learning to intelligently classify your data. They're most useful classifying data unique to an organization like specific kinds of contracts, invoices, or customer records. 
This method of classification is more about training a classifier to identify an item based on what the item is, not by elements that are in the item (pattern matching). Two types of classifier are available:
Pre-trained classifiers: Microsoft Purview comes with five pretrained classifiers that detect and classify things like resumes, source code, harassment, profanity, and threat (relates to committing violence or doing physical harm).
Custom trainable classifiers: They're most useful when classifying data unique to an organization, like specific kinds of contracts, invoices, or customer records.

In Microsoft Purview, you implement data loss prevention (DLP) by defining and applying DLP policies. With a DLP policy, you can identify, monitor, and automatically protect sensitive items 

DLP policies are how you monitor the activities that users take on sensitive items at rest, sensitive items in transit, or sensitive items in use and take protective actions.

All DLP monitored activities are recorded to the Microsoft 365 Audit log by default and routed to Activity explorer. 

Endpoint DLP enables you to audit and manage the many activities users take on sensitive items that are physically stored Windows 10, Windows 11, or macOS devices. 

Microsoft Purview Insider Risk Management is a solution that helps minimize internal risks by enabling an organization to detect, investigate, and act on risky and malicious activities

Insider risk management helps organizations to identify, investigate, and address internal risks. 

Adaptive Protection in Microsoft Purview integrates Microsoft Purview Insider Risk Management with Microsoft Purview Data Loss Prevention (DLP). When Insider Risk Management identifies a user who is engaging in risky behavior, they're dynamically assigned an insider risk level. Then adaptive protection can automatically create a DLP policy to help protect the organization against the risky behavior that's associated with that insider risk level. As users insider risk levels change in insider risk management, the DLP policies applied to users can adjust.

Electronic discovery, or eDiscovery, is the process of identifying and delivering electronic information that can be used as evidence in legal cases.

Microsoft Purview Compliance Manager that helps you automatically assess and manage compliance across your multicloud environment.

Compliance Manager can help you throughout your compliance journey, from taking inventory of your data protection risks to managing the complexities of implementing controls, staying current with regulations and certifications, and reporting to auditors

OKRs (objectives and key results) in Microsoft Purview are trackable business objectives tied to governance domains and data products to emphasize the value of business data.

### the key features of the Microsoft Purview Data Catalog:
* Governance domains
* Data products
* Glossary terms
* Critical data elements
* OKRs
* Data access policies
* Search and browse
* Health management
* Data quality



