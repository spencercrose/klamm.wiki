## Klamm Data Model

This document outlines the Klamm Data Model, detailing various components related to forms, business rules, integrations, error handling, styling, organizational structure, and core system utilities. The listed models correspond to the tables described in each section.

### Forms and Data Capture

* **Forms and Versions**:
    * `forms` (Model: `Form`) stores general form information such as ID, title, purpose, and associated ministry. [cite: 1]
    * `form_versions` (Model: `FormVersion`) tracks different iterations of a form, including the requester, approver, and deployment status. [cite: 2]
* **Form Fields**:
    * `form_fields` (Model: `FormField`) defines individual fields within forms, including their name, label, data type, and data binding information. [cite: 3]
    * `containers` (Model: `Container`) helps organize fields within forms. [cite: 4]
* **Field Groups**:
    * `field_groups` (Model: `FieldGroup`) allows for grouping related form fields, which can also be repeatable (repeater column). [cite: 4]
    * `field_group_instances` (Model: `FieldGroupInstance`) represents specific instances of these groups within a form version. [cite: 5]
* **Form Instance Fields**:
    * `form_instance_fields` (Model: `FormInstanceField`) customizes form fields for specific form versions or field group instances, allowing for overrides of labels, data bindings, and masks. [cite: 6]
* **Data Types and Validation**:
    * `data_types` (Model: `DataType`) defines various data types. [cite: 7]
    * `form_field_validations` (Model: `FormFieldValidation`) and `form_instance_field_validations` (Model: `FormInstanceFieldValidation`) specify validation rules for fields. [cite: 7]
    * `form_field_date_formats` (Model: `FormFieldDateFormat`) and `form_instance_field_date_formats` (Model: `FormInstanceFieldDateFormat`) handle date formatting. [cite: 8]
* **Dynamic Behavior**:
    * `form_instance_field_conditionals` (Model: `FormInstanceFieldConditionals`) stores dynamic field behavior based on conditions. [cite: 8]
* **Data Sources**:
    * `form_data_sources` (Model: `FormDataSource`) defines external data sources that forms can use, including connection details. [cite: 9]
* **Form Metadata**:
    * `fill_types` (Model: `FillType`) [cite: 10]
    * `form_frequencies` (Model: `FormFrequency`) [cite: 10]
    * `form_locations` (Model: `FormLocation`) [cite: 10]
    * `form_reaches` (Model: `FormReach`) [cite: 10]
    * `form_tags` (Model: `FormTag`) [cite: 10]
    * `form_repositories` (Model: `FormRepository`) [cite: 10]
    * `form_business_area` (implied, related to `BusinessArea` model) [cite: 10]
    * `form_form_location` (implied, related to `FormLocation` model) [cite: 10]
    * `form_links` (Model: `FormLink`)
    * `form_software_source` (Model: `FormSoftwareSource`)
    * `form_workbench_path` (Model: `FormWorkbenchPath`)

### Business Rules Engine (BRE)

* **BRE Fields and Groups**:
    * `bre_fields` (Model: `BREField`) and `bre_field_groups` (Model: `BREFieldGroup`) define elements used in business rules processing. [cite: 10]
    * `bre_data_types` (Model: `BREDataType`) and `bre_value_types` (Model: `BREValueType`) define the types of data used in BRE. [cite: 11]
* **BRE Rules and Validation**:
    * `bre_rules` (Model: `BRERule`) define the business rules. [cite: 12]
    * `bre_data_validations` (Model: `BREDataValidation`) and `bre_validation_types` (Model: `BREValidationType`) handle data validation within the BRE context. [cite: 12]
* **Relationships**:
    * `bre_field_bre_field` (implied as a pivot table, likely not a direct model but managing relationships between `BREField` instances) and `bre_rule_bre_rule` (implied as a pivot table, likely not a direct model but managing relationships between `BRERule` instances) define hierarchical relationships between fields and rules, respectively. [cite: 13]
    * `bre_field_bre_rule_input` and `bre_field_bre_rule_output` link BRE fields to rules as inputs and outputs. [cite: 14]

### Integration and External Systems

* **Boundary Systems**:
    * `boundary_systems` (Model: `BoundarySystem`) represent external or internal systems interacting with the application. [cite: 15]
    * `boundary_system_contacts` (Model: `BoundarySystemContact`) and `boundary_system_contact_emails` (Model: `BoundarySystemContactEmail`) manage contact information for these systems. [cite: 16]
* **Interfaces**:
    * `boundary_system_interfaces` (Model: `BoundarySystemInterface`) describes the actual interfaces between systems, including details like transaction frequency, protocol, data format, and security. [cite: 16]
* **Tags**:
    * `boundary_system_tags` (Model: `BoundarySystemTag`) and `boundary_system_interface_tag` (implied as a pivot table, likely not a direct model but managing relationships between `BoundarySystemInterface` and `BoundarySystemTag` instances) allow for tagging interfaces. [cite: 17]
* **Generic Integrations**:
    * `integrations` (Model: `Integration`), `momus_r_s` (Model: `MomusR`), and `lookups` (Model: `Lookup`) appear to support more general integration definitions and lookup data. [cite: 17]
* **ICM (CRM/CDW Integration)**:
    * `icm_cdw_fields` (Model: `ICMCDWField`) seems to link to a Customer Data Warehouse (CDW) or CRM system, defining fields within that system. [cite: 18]
    * `bre_field_icm_cdw_field` (implied as a pivot table, likely not a direct model but managing relationships between `BREField` and `ICMCDWField` instances) links BRE fields to these ICM/CDW fields. [cite: 19]
* **Siebel Integration**:
    * A set of tables (`bre_field_siebel_applet`, `bre_field_siebel_business_component`, `bre_field_siebel_business_object`, `bre_field_siebel_field`, `bre_field_siebel_table`) indicates specific integration points with Siebel CRM, mapping BRE fields to Siebel components. [cite: 19]
    * Corresponding Siebel models are: `SiebelApplet`, `SiebelApplication`, `SiebelBusinessComponent`, `SiebelBusinessObject`, `SiebelBusinessService`, `SiebelClass`, `SiebelEimInterfaceTable`, `SiebelField`, `SiebelIntegrationObject`, `SiebelLink`, `SiebelProject`, `SiebelScreen`, `SiebelTable`, `SiebelValue`, `SiebelView`, `SiebelWebPage`, `SiebelWebTemplate`, `SiebelWorkflowProcess`. [cite: 29]

### ICM Error Lookup Tool

* **Error Categories**:
    * `error_actors` (Model: `ErrorActor`), `error_data_groups` (Model: `ErrorDataGroup`), `error_entities` (Model: `ErrorEntity`), `error_integration_states` (Model: `ErrorIntegrationState`), and `error_sources` (Model: `ErrorSource`) categorize different aspects of errors. [cite: 20]
* **Error Messages**:
    * `icm_error_messages` and `mis_integration_errors` store specific error messages, business rules, and proposed fixes. [cite: 21]
    * `icm_system_messages` (Model: `SystemMessage`) provides system-level messages. [cite: 21]

### Imports and Exports

* `imports` and `exports` manage data import and export processes, tracking file names, paths, processed rows, and status. [cite: 22]
* `failed_import_rows` records details of rows that failed during import. [cite: 23]

### Styling

* `styles` (Model: `Style`), `style_instances` (Model: `StyleInstance`), `field_group_style_pdf`, `field_group_style_web`, `form_field_style_pdf`, and `form_field_style_web` handle the styling for forms and field groups for both web and PDF outputs. [cite: 24]

### Organizational Structure

* `ministries` (Model: `Ministry`), `business_areas` (Model: `BusinessArea`), `contacts` (Model: `Contact`) establish the organizational structure and contacts within the system. [cite: 25]

### Core System and Utility Tables

* **Logging and Auditing**:
    * `activity_log` tracks system activities and changes, including details about the actor and affected subjects. [cite: 26]
* **Caching and Job Management**:
    * `cache` (Model: `Cache`), `cache_locks` (Model: `CacheLock`), `jobs` (Model: `Job`), and `failed_jobs` (Model: `FailedJob`) manage system caching and background processing, including handling of failed tasks. [cite: 27]
* **Migrations**:
    * The `migrations` table tracks database schema changes over time. [cite: 27]
* **Notifications**:
    * The `notifications` table (Model: `Notification`) stores system notifications for users. [cite: 28]
* **Authentication and Authorization**:
    * `password_reset_tokens` (Model: `PasswordResetToken`), `personal_access_tokens` (Model: `PersonalAccessToken`), `permissions` (Model: `Permission`), `roles` (Model: `Role`), `model_has_permissions` (implied pivot), `model_has_roles` (implied pivot), and `users` (Model: `User`) are standard tables for user management, authentication, and role-based access control. [cite: 29]
* **Sessions**:
    * The `sessions` table (Model: `Session`) likely manages user session data. [cite: 29]
* **Other Common Models**:
    * `PopularPageSystemMessage` [cite: 29]
    * `SelectOptionInstance` [cite: 29]
    * `SelectOptions` [cite: 29]
    * `UserType` [cite: 29]
    * `ValueType` [cite: 29]
    * `Xml` [cite: 29]