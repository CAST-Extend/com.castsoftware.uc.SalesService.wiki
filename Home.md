Welcome to the com.castsoftware.uc.SalesService wiki!
Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License.
Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.
# Table of Content
  [Introduction](#Introduction)

  [In what situation should you install this extension?](#Inwhat)

  [AIP Console compatibility](#AIPConsole)

  [Supported DBMS servers](#Supported)

  [Configuration instructions](#Configuration)

  [Analysis processing](#Analysis)

  [Checks to be performed upon analysis](#Checks)

  [What results can you expect?](#What)

  [Known issues](#Known)

  [Limitations and potential enhancements](#Limitations)

  [Release Notes](#Release)



## Introduction
The Sales Service extension generates links between JAXS RS operations(GET,POST,PUT,DELETE) to Java Method of the Service Class via the Controller's methods which are referred through service_definition_common*.xml XML files. This is a custom framework used by the customer and only specific to thier account.

## In what situation should you install this extension?
Use this extension to cover the transactions of an application using CAST Management Studio or AIP Console. A UA job needs to be added to cover this extension(SalesService)

## AIP Console compatibility
This extension has been tested with AIP Console 1.15.x and above, and AIP 8.3.22 and above.

## Supported DBMS servers
This extension is compatible with CSS 2.0/3.0

## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. A UA job needs to be added.

## Analysis processing
The analysis automatically executes the extension during the UA analysis and after the Application scan completes (Application_end).

## Checks to be performed upon analysis
The output can be validated using Enlighten and Transaction coverage between JAXRS operation to Service Methods which actually end up to Database. 

## What results can you expect?
The links between JAXS RS operations(GET,POST,PUT,DELETE) to Java Method of the Service Class via the Controller's methods:
![](https://user-images.githubusercontent.com/66819822/89180006-858f2c80-d5ae-11ea-8458-f132db4c96e6.PNG)
XML file looks like this
![](https://user-images.githubusercontent.com/66819822/89179993-80ca7880-d5ae-11ea-98ed-68a0a2c01042.PNG)
For ignoring the reference in Dashboard the below can be done :
![](https://user-images.githubusercontent.com/66819822/90730529-e6746f80-e2e5-11ea-8ccc-76386c97079f.PNG)
## Known issues
None

## Limitations and potential enhancements
None

## Release Notes
Version 1.0.0
 Initial publication
Version 1.0.1
 It will parse *services*.xml also, made change in logic to parse the JAX-RS/Spring MVC links. Tag management also adjusted to parse this xml where we had  service  tag instead of sales-service tag as given above.
Version 1.0.2
Change in Property IDs due to conflict with Fusion Framework Extension in the same Application in Customer Environment.
