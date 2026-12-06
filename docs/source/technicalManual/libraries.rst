Libraries
=========
In Raven, the MDI FHIR server and import functionality are implemented using the libraries listed below. 
Developers implementing MDI IG functionality in their own systems can use Raven as a reference implementation 
and take advantage of these libraries.

The libraries are available for Java and .NET and are open source. Details about each library are provided below.

MDI JavaLib
------------
The MDI Java Library implements the following FHIR Implemtation Guides (IG)

  - Medicolegal Death Investigation (MDI) FHIR IG | http://hl7.org/fhir/us/mdi/
  - Vital Records Death Reporting (VRDR) FHIR IG profiles that MDI FHIR IG builds upon | http://hl7.org/fhir/us/vrdr/
  - Vital Records Common Library (VRCL) FHIR IG profiles that MDI FHIR IG builds upon | https://hl7.org/fhir/us/vr-common-library/2024Jan/

The model profiles are built with the annotation package and base model definitions from HAPI-FHIR (https://hapifhir.io/)

MDI Javalib is available as a buildable source package in the MortalityReporting github organization (https://github.com/MortalityReporting/MDI_javalib)

The library is built as a maven project and can be added as a dependency to existing projects (https://maven.apache.org/)

User can use the MDI Javalib to
  - Deserialize JSON or XML into java objects
  - Create new resources from an internal data source
  - Serialize java objects into JSON or XML for transmission

MDI .NET
--------
The .NET Library implements the following FHIR Implementation Guides (IG)

  - Medicolegal Death Investigation (MDI) FHIR IG | http://hl7.org/fhir/us/mdi/
  - Vital Records Death Reporting (VRDR) FHIR IG profiles that MDI FHIR IG builds upon | https://hl7.org/fhir/us/vrdr/STU3/index.html
  - Vital Records Common Library (VRCL) FHIR IG profiles that MDI FHIR IG builds upon | https://hl7.org/fhir/us/vr-common-library/STU2/index.html
  - Violent Death and Overdose Reporting (VDOR) FHIR IG | https://build.fhir.org/ig/HL7/fhir-vdor/
  - US Core FHIR IG profiles that MDI FHIR IG builds upon | https://hl7.org/fhir/us/core/STU5.0.1/index.html

All profiles are built on top of standard .NET FHIR classes (https://github.com/FirelyTeam/firely-net-sdk). 

MDI and VDOR FHIR IGs are fully implemented while others are partially implemented to support the MDI and VDOR IGs. 
MDI .NET libraries are available for download from nuget.org. Simply search by "MDI FHIR" at the c# package management 
in Visual Studio or Visual Studio Code. If you want to download from nuget.org site, the link will be 
https://www.nuget.org/packages?q=MDI+FHIR. The result will show up as follow, and C# developers need to install
all dependent packages. 

.. image:: 
   ../images/mdi_in_nuget.png
   :alt: MDI IG Libraries in Nuget.org


Source codes are also available for developers who are willing to contribute to the IG library developement in .net - https://github.com/MortalityReporting/fhir-ig-dotnet 
