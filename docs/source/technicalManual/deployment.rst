.. _deployment:

Deployment
==========

Docker
------
For quick Docker deployment information, please see the Raven Platform repository at https://github.com/MortalityReporting/raven-platform-2.

Non-Docker
----------
For Non-Docker deployment, please see each individual component repository.

* Raven (MDI) Dashboard - https://github.com/MortalityReporting/mdi-dashboard
* MDI Import - https://github.com/MortalityReporting/mdi-import
* MDI Validator - https://github.com/MortalityReporting/mdi-fhir-validator
* MDI FHIR Server - https://github.com/MortalityReporting/mdi-fhir-server
  * Note: Covers both Raven FHIR Server and BlueJay FHIR Server.

Raven also requires a database server and an authoritization server. For open source options, Postgres and KeyCloak are recommended.