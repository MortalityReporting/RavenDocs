.. _validation-comparison:

Validation and Comparison
=========================
For testing support, Raven provides record validation and comparison features.

MDI FHIR Validation
-------------------
The Raven MDI FHIR Validator feature is a wrapper for the official FHIR validation engine. It is pre-loaded with both fully published and continuous integration build versions of the MDI FHIR IG and related FHIR IGs, including proof of concept/prototype IGs such as the Violent Death and Overdose Reporting (VDOR) IG.

The MDI FHIR Validator is available as a standalone feature in the left navigation menu and is also embedded in features such as JSON Record Import and Testing Event Management.

The MDI FHIR Validator allows users to submit a JSON or XML FHIR Resource, and validate against a specific IG version. Both FHIR Bundles and individual resources are supported. While the official FHIR Validator interface supports this directly, the MDI FHIR Validator wrapper streamlines the process for the MDI domain and makes all relevant IGs available without users being required to manage the FHIR artifacts.

.. image:: ../images/validator/validator_2026_1.png
   :alt: Raven Record Validator Format, IG, and Version selection.

Selecting the "Upload" button opens the file select interface and allows users to select a local JSON or XML file to load. Users may also paste their FHIR Resource into the text area directly.

Selecting "Format Input" will format the provided JSON or XML to be more legible if needed (also known as "pretty print").

When ready, selecting "Submit" will send the FHIR Resource provided to the MDI FHIR Validator backend, and return results.

.. image:: ../images/validator/validator_2026_2.png
   :alt: Raven Record Validator Results List.

Users may toggle the type of results reported. Errors should be resolved whenever possible, though some errors may not be able to be resolved because of bugs in IG design. Warnings should be reviewed as they might sometimes represent a validation issue that cannot be handled automatically by the validator.

The validation results can be exported by clicking the "Export Results" button. This provides a ZIP file which contains the submitted resource, the validation report as a PDF, and a README file with more information on reading the report.

For some testing events, the validation report may be submitted as evidence of successful FHIR data testing. For more information, see :ref:`event-management`.

Record Comparison
-----------------
The Record Comparison Tool is a feature to compare user generated test records with valid MDI FHIR IG MDI-and-EDRS FHIR records provided by the Raven FHIR Server. (Toxicology-to-MDI and Death Certificate Review are not currently supported.)

.. image:: ../images/comparison/comparison_2026_1.png
   :alt: Raven Record Comparison.

Users participating in Test Events may be provided with a set of test cases for which they will be asked to generate MDI FHIR IG MDI-and-EDRS Bundles. User generated records will then compare their those records side-by-side comparison against the known-valid versions.

.. image:: ../images/comparison/comparison_2026_2.png
   :alt: Raven Record Comparison Results.

By reviewing the user generated and known valid cases this way, implementers can quickly spot issues in FHIR Resource structures or value assignment and ensure their FHIR data contents are correctly populated.

