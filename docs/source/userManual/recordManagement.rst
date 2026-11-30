.. _record-management:

Record Management
=================

Record Import
-------------
Record Import is a Raven feature that allows users to import several data formats into the Raven FHIR Server.

* FHIR Bundles (Note: Must be validated.)
* XLSX Spreadsheets (.xlsx)
* Comma-separated Values (.csv)

XLSX and CSV Templates
^^^^^^^^^^^^^^^^^^^^^^
Due to the complexity of MDI FHIR Records, import templates are provided in XLSX and CSV (MDI-and-EDRS use case only) formats for each MDI FHIR IG use case: MDI-and-EDRS data exchange, Toxicology-to-MDI reports, and Death Certificate Review. These templates provide a stepping stone for testing when transitioning from non-FHIR compliant systems to FHIR and/or the MDI FHIR IG.

This allows users to leverage their own data with other features of the application such as the Record Viewer or Workflow Simulator, even prior to implementation of FHIR and the MDI FHIR IG in their own systems. The generated MDI FHIR IG records can also serve as reference examples for users who are learning the expected data structures.

JSON MDI FHIR Bundles
^^^^^^^^^^^^^^^^^^^^^
Users may also import previously generated FHIR JSON Bundles through the Record Import feature. Users who have already begun implementing FHIR in their own systems can import previously generated JSON Bundles and use them with other Raven features.

For HL7 Connectathon or other testing events, participants may be given test case data from which they generate a record. After generating the record from their own systems, participants compare it with a known-valid example in the Raven Record Comparison tool. Please see ":ref:`validation-comparison`" for more information.

Instructions
^^^^^^^^^^^^

Start by selecting "Import" on the left nav menu. When on the Record Import screen, select import type as shown below.

.. image::
   ../images/record-import/import_2026_1.png
   :alt: Raven Record Import Type Selection

JSON Import
+++++++++++
For the JSON import option, you must provide an MDI FHIR IG Document or Message Bundle for one of the supported MDI FHIR IG use cases/workflows. You may select a local file to load (with an extension of .json) or paste your JSON directly into the provided input area. User-provided JSON must pass validation before it can be loaded into the Raven FHIR Server. Once you have provided your FHIR Bundle, you may select "Validate Record" to start the validation process.

.. image::
   ../images/record-import/import_2026_2.png
   :alt: Raven Record Import JSON Input and Validation

Once the validation is complete, the results will be provided below the JSON input area. If there are errors, you must resolve them before submission is enabled. Note that warnings or other levels of validation reported do not block submission.

Template (XLSX/CSV) Import
++++++++++++++++++++++++++
When importing via spreadsheet template, users should first download the provided sheets in their preferred format. The download list can be found in the right-hand column of the Record Import feature as shown below.

.. image::
   ../images/record-import/import_2026_3.png
   :alt: Raven Record Import Download Template List

For users who cannot generate FHIR JSON for testing, or are unfamiliar with the FHIR standard in general, these templates provide an easy method of converting records to FHIR for use within Raven and as an educational reference. Users can enter individual case data as plaintext and use the importer to generate the corresponding MDI FHIR IG record.

An example of the template spreadsheet is shown below. You can view the import template schemas in full at :doc:`Raven Import XLSX/CSV Spreadsheet Definitions <template-schemas>`.

.. image:: 
   ../images/record-import/RavenXLSXFileHeader.png
   :alt: A screenshot of the MDI-and-EDRS XLSX template.

.. toctree::
   :maxdepth: 1
   :hidden:

   template-schemas

Multiple records may be imported at once. For the XLSX versions of the import template, a single decedent record or toxicology report is a column. In the CSV version, a single record is a row.

Once you have completed filling out the template, select “Browse for Import Spreadsheet,” choose the completed file, and then select Submit.

.. image:: 
   ../images/record-import/import_2026_4.png
   :alt: The submission step for Import Templates showing the browse and submit buttons.

Once your file is submitted successfully, a report is displayed documenting what values were mapped to which fields. One record is displayed at a time, and records may be selected in the left column by decedent name. Users may also select to view the generated FHIR Bundle by selecting "MDI FHIR Bundle" in the right-hand mapping column.

.. image:: 
   ../images/record-import/import_2026_5.png
   :alt: The submission step for Import Templates showing results.


Record Viewer
-------------
The Record Viewer allows the browsing and viewing of Raven FHIR Server records for the three supported MDI FHIR IG use cases. The Record Viewer provides a user-friendly form view to review data loaded on the Raven FHIR Server.

The sections of the Record Viewer are organized in accordance with the design of the MDI FHIR IG to serve as an educational 
tool to better understand the data structures.

.. image:: ../images/record-viewer/case_viewer.png
   :alt: Raven Record Viewer Diagram
  
The Record Viewer also features a FHIR Resource Explorer, which allows users to select a field and see the underlying FHIR Resource structure containing the related data. The FHIR Resource Explorer can be toggled between JSON and XML formats, as well as a human-readable “narrative view” when the narrative field is provided in the FHIR Resource.

The FHIR Explorer will default to showing the entire FHIR Document or Message Bundle. When an individual field is selected, users may return to the Bundle by clicking on the case header at the top of the viewer.