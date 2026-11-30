.. _event-management:

Testing Event Management
========================
The Event Management feature of Raven provides functions to support testing events, including HL7 Connectathons.

.. note::
    Event Management is not supported in the Community Edition of Raven. For more information, please see :doc:`Raven Versions and Editions <versionsEditions>`.

How Events Work
---------------
Events are collections of test scenarios. Each scenario may be either a workflow simulator module or a file upload with instructions. Events track users' status of scenarios, as well as the total number of completed scenarios. Files are typically validation records, screenshots, or other documents that prove success for a given task. 

.. image:: ../images/event-manager/event-manager_2026_2.png
   :alt: Raven Event Manager - Event Test Scenarios Status.

.. image:: ../images/event-manager/event-manager_2026_3.png
   :alt: Raven Event Manager - Event Test Scenario File Upload.

For example, an event around testing a Toxicology workflow might consist of the Workflow Simulator Onboarding module as a first scenario to show basic connectivity to a server, with Raven acting as a client. In other words, a CMS Vendor would test their toxicology record ingestion with Raven acting in the place of a LIMS. It may then move onto the Toxicology Submission workflow module as the next test scenario, showing that the vendor can fully receive the toxicology records in the MDI FHIR IG data structures.

.. note::
    Events are specially managed on the Raven MDI FHIR Server as FHIR Questionnaire resources. Currently, new events must be built manually by developers.

Event Participation
-------------------
Registration
~~~~~~~~~~~~
The Event Registration page shows a list of events available for registration as well as events for which the user is already registered.

To register for an event, find it in the event list and select the "Register for Event" button.

.. image:: ../images/event-manager/event-manager_2026_1.png
   :alt: Raven Event Manager - Event Registration.

Completing Events
~~~~~~~~~~~~~~~~~
Once the user is registered in one or more events, the event scenarios may be completed by going into the "My Events" option in the left navigation menu.

.. image:: ../images/event-manager/event-manager_2026_2.png
   :alt: Raven Event Manager - Active Events

Most event scenarios use one of the workflow simulator modules depending on what is being tested at a given event.

Some event scenarios require a file upload as a way to review outcomes or as an attestation that a task was completion by participants. For example, the participant may be asked to upload a FHIR Validation report.

These scenarios provide instructions on how to complete a task or obtain documentation requested. Once ready, the user may select the "Submit Documentation" button at the bottom to open a file upload window.

.. image:: ../images/event-manager/event-manager_2026_3.png
   :alt: Raven Event Manager - Upload FHIR Validation.

The user may select any number of files to upload (which may be limited by file type and size).

.. warning::
   Users should upload all relevant files at one time. Submitting new files replaces previous submissions. All previous submissions will be lost.

Administering Events
--------------------
Administrative users have access to a special panel that allows a review of all users' event status as well as links to download file submissions to be reviewed. Administrators may manually modify the status of a test scenario as needed, such as to mark a test complete after file review or to reset a status as needed.

Administrative users may also export a PDF summarizing the event success or failure for attestation purposes.

.. image:: ../images/event-manager/event-manager_2026_4.png
   :alt: Raven Event Manager - Admin Panel.
