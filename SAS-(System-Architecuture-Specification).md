# Contents
* [Changelog](#changelog)
* [1. Introduction](#1-Introduction)
    * [1.1. Glossar](#11-glossar)
* [2. System Overview](#2-system-overview)
    * [2.1. System Environment](#21-system-environment)
    * [2.2. Software Environment](#22-software-environment)
    * [2.3. Quality Goals](#23-quality-goals)
        * [2.3.1. Usability](#231-usability)
        * [2.3.2. Maintainability](#232-maintainability)
        * [2.3.3. Portability](#233-portability)
* [3. Architectural Concept](#3-architectural-concept)
    * [3.1 Architectural Model](#31-architectural-model)
    * [3.2 Component Diagram](#32-component-diagram)
* [4. Systemdesign](#4-systemdesign)
* [5. Subsystemspecification](#5-subsystemspecification)
    * [5.1 <MOD.001>: REST API (Backend)](#51-mod001-rest-api-backend)
    * [5.2 <SUBMOD.001.001>: Get AML Files](#52-submod001001-get-aml-files)
    * [5.3 <SUBMOD.001.002>: Upload AML File](#53-submod001002-upload-aml-file)
    * [5.4 <SUBMOD.001.003>: Get AML File by id](#54-submod001003-get-aml-file-by-id)
    * [5.5 <SUBMOD.001.004>: Edit AML File](#55-submod001004-edit-aml-file)
    * [5.6 <SUBMOD.001.005>: Delete AML File](#56-submod001005-delete-aml-file)
    * [5.7 <MOD.002>: Database](#57mod002-database)
    * [5.8 <MOD.003>: Graphical User Interface (Frontend)](#58-mod003-graphical-user-interface-frontend)
    * [5.9 <SUBMOD.003.001>: Filtering](#59-submod003001-filtering)
    * [5.10 <SUBMOD.003.002>: Paging](#510-submod003002-paging)
* [6. Technical Concepts](#6-technical-concepts)
    * [6.1 Persistence](#61-persistence)
    * [6.2 User Interface](#62-user-interface)
    * [6.3 Ergonomics](#63-ergonomics)
    * [6.4 Communication with other IT-Systems](#64-communication-with-other-it-systems)
    * [6.5 Deployment](#65-deployment)
    * [6.6 Data Validation](#66-data-validation)
    * [6.7 Exception Handling](#67-exception-handling)
    * [6.8 Internationalisation](#68-internationalisation)
    * [6.9 Testability](#69-testability)
    * [6.10 Availability](#610-availability)
* [7. Figures](#7-figures)

# Changelog
| Version  | Date          | Author         | Comment                    |
| -------- |---------------|----------------|----------------------------|
| 0.1      | 24.10.2020    | Nils-Christopher Wiesenauer | created                    |
| 0.2      | 26.10.2020    | Nils-Christopher Wiesenauer | added headings and table of contents |
| 0.3      | 30.10.2020    | Nils-Christopher Wiesenauer | finished system overview, architectural concept and systemdesign |
| 0.4      | 31.10.2020    | Nils-Christopher Wiesenauer | added subsystemspecification |
| 0.5      | 01.11.2020    | Nils-Christopher Wiesenauer | finished technical concepts |
| 0.6      | 08.11.2020    | Nils-Christopher Wiesenauer | added figures and fixed some issues |

# 1. Introduction

The goal of this project is to develop a software that supports the conversion from an AML file to JSON stored in a database. The main part of this software should be the handle of such a storage in a database. 
There also should be a tool with a graphical user interface, which uses a REST API to upload AML files and to show, edit, delete the converted JSON files.

# 1.1 Glossar

| | |
|-----|-----------------------------------|
| **API** | Application Programming Interface |
| **AML** | Automation Markup Language is an open standard data format for storing and exchanging plant planning data. |
| **Angular** | Angular is a TypeScript based front-end framework which is published as open source software |
| **ExpressJS** | ExpressJS is the most popular Node web framework and is the underlying library for several other popular Node web frameworks. It provides many mechanisms. |
| **GUI** | Graphical User Interface |
| **JSend** | JSend is a specification for a simple, no-frills, JSON based format for application-level communication. |
| **MongoDB** | MongoDB is a document-oriented NoSQL database used for high volume data storage. |
| **ngx-translate** | Internationalization (i18n) library for Angular |
| **NodeJS** | NodeJS is a JavaScript free and open source cross-platform for server-side programming that allows users to build network applications quickly. |
| **npm** | Node Package Manager |
| **REST** | Representational State Transfer |
| **XML** | Extensible Markup Language is a markup language to save data in an organized way, to make it human- and machine-readable. |

# 2. System Overview

The system will work as follows: The user specifies an AML file on the web-app and uploads it via a HTTP POST request. The frontend checks the file type via form. The REST API checks the size of that file. If the type and size are valid, the system performs the conversion to the JSON format after uploading it. The result will be saved in the MongoDB database as a document. This saved document will be returned to the frontend as a JSend response. In the Angular GUI it will be listed for the user to perform actions like edit, download, and delete.

## 2.1. System Environment 

There will be a way to access the API via web browser and HTTP requests. 
Firstly, the REST API can be implemented into other projects. Other developers can use the backend for their own projects and define how the result should be used. 
Secondly, the GUI will give the user an interface to access the database and the option to either upload an AML file or just show, edit, and delete the converted result as a JSON document. 

## 2.2. Software Environment

The system requires a NodeJS version 12.x to download the needed npm packages and run the system. The REST API can be implemented into any kind of frontend framework that knows how to handle HTTP requests and JSend.

## 2.3. Quality Goals

The following quality goals listed below should be achieved by the following architecture.

### 2.3.1. Usability

By offering the tool for any web browser, a high degree of user-friendliness is achieved for everybody. This means, users can work with the graphical user interface on any web browser.

### 2.3.2. Maintainability

Dividing the project into smaller modules should help to make the software easier to analyse, maintain, update, and modify. The result of dividing the software into smaller modules is shown in chapter 3. Architectural Concept.

### 2.3.3. Portability

The front- and the backend will be portable. This means that the functionality to convert an AML file to JSON should be easily integrable by other software products.

# 3. Architectural Concept

The system will be based on the MEAN (MongoDB, Express.js, Angular, Node.js)-Stack with the CRUD (Create, Read, Update, Delete) functionality in the backend.

## 3.1. Architectural Model

The system can be divided into three main parts. 
Firstly, the frontend GUI, where the user can upload, edit, show, and delete an AML file. Secondly, the REST API handles the conversion of the AML file to JSON, CRUD functionalities and the connection to the database. Finally, the database is used to store the files.

<figure>
  <img width="700" alt="Architecture Model" src="https://elementies.com/images/aml/architectural-concept-figure.jpg">
  <br>
  <figcaption><i>Figure 1 - Architectural Model</i></figcaption>
</figure>

## 3.2. Component Diagram

<figure>
  <img width="700" alt="Component Diagram" src="https://elementies.com/images/aml/component-diagram-figure.jpg">
  <br>
  <figcaption><i>Figure 2 - Component Diagram</i></figcaption>
</figure>

<br><br>
The main part of the whole project is the connection between all the three developed services. It is divided in frontend, backend, and database. Front- and backend can work as a stand-alone project. They communicate via HTTP requests to upload, edit, and delete an AML file.

The backend contains CRUD functionalities for the stored AML files. Only the backend is authorized to store, get, and update data in the defined table in the database. 

MongoDB is used as database. It is a document-oriented NoSQL database used for high volume data storage. Every uploaded AML file is stored in it with a well-defined schema.

The GUI allows the user to access the REST API with HTTP requests to interact with the database and to perform actions like show, edit and delete an AML file. Ngx-translate will be used for the internationalization here.

Additionally, the response from back- to frontend will be in the JSend format to get status, status code, description as a message and the data in a better way to handle in the frontend. With an own developed api.service.ts in the frontend, these responses will be shown in a dialog with all needed information.

# 4. Systemdesign

<figure>
  <img width="700" alt="Systemdesign" src="https://elementies.com/images/aml/systemdesign-figure.jpg">
  <br>
  <figcaption><i>Figure 3 - Systemdesign</i></figcaption>
</figure>

# 5. Subsystemspecifiation

## 5.1. <MOD.001>: REST API (Backend)

This REST API is the most important module because it contains the logic for converting the AML file to JSON. It also includes the authorization to the database.

|   |   |
|---|---|
| **<MOD.001>** | REST API (Backend) |
| **System requirements covered:** | /LF110/ |
| **Service:** | <ul><li>Providing a REST API with CRUD</li><li>Connection with authorization to the MongoDB database</li></ul> |
| **Interfaces:** | <ul><li>POST request to upload the AML file with the conversion to JSON and to store it in the database</li><li>GET requests to get AML files</li><li>PUT request to update/edit a stored AML file</li><li>DELETE request to delete a stored AML file</li></ul> |
| **External Data:** | <ul><li>Input data from the GUI</li><li>Output JSend (response)</li></ul> |
| **Endpoints:** | <ul><li>**GET /file** - Get all existing files</li><li>**POST /file** - Add a new file</li><li>**GET /file/{id}** - Finds file by id</li><li>**PUT /file/{id}** - Update an existing file</li><li>**DELETE /file/{id}** - Delete an existing file</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/tree/master/SOURCE/BACKEND |

<figure>
  <img width="900" alt="Swagger UI: Rest API Endpoints" src="https://elementies.com/images/aml/swaggerui-endpoints.png">
  <br>
  <figcaption><i>Figure 4 - Swagger UI: REST API Endpoints</i></figcaption>
</figure>


## 5.2. <SUBMOD.001.001>: Get AML Files

This submodule contains the functionality to get all AML files or one AML file base on the ID from the database.

|   |   |
|---|---|
| **<SUBMOD.001.001>** | Get all stored AML Files |
| **System requirements covered:** | /LF80/ |
| **Service:** | <ul><li>GET request to get all stored AML files</li></ul> |
| **Interfaces:** | <ul><li>Response as JSend</li></ul> |
| **Endpoint:** | <ul><li>**GET** /file</li></ul> |
| **External Data:** | <ul><li>Output JSend</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/blob/master/SOURCE/BACKEND/aml-database-management-api/server.js |

<figure>
  <img width="900" alt="Swagger UI: GET /file" src="https://elementies.com/images/aml/swaggerui-get-files.png">
  <br>
  <figcaption><i>Figure 5 - Swagger UI: GET /file</i></figcaption>
</figure>

## 5.3. <SUBMOD.001.002>: Upload AML File

This submodule performs the conversion and storage of an AML file. It takes the information from the frontend and stores the converted file in the MongoDB database.

|   |   |
|---|---|
| **<SUBMOD.001.002>:** | Conversion from AML to JSON logic |
| **System requirements covered:** | /LF20/, /LF30/ |
| **Service:** | <ul><li>POST request to upload the AML file with the conversion logic to JSON and to store it in the database</li></ul> |
| **Interfaces:** | <ul><li>Response as JSend</li></ul> |
| **Endpoint:** | <ul><li>**POST** /file</li></ul> |
| **External Data:** | <ul><li>Input data from the GUI as request body</li><li>Output JSend</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/blob/master/SOURCE/BACKEND/aml-database-management-api/server.js |

<figure>
  <img width="900" alt="Swagger UI: POST /file" src="https://elementies.com/images/aml/swaggerui-post-file.png">
  <br>
  <figcaption><i>Figure 6 - Swagger UI: POST /file</i></figcaption>
</figure>

## 5.4. <SUBMOD.001.003>: Get AML File by ID

This submodule contains the functionality to get all AML files or one AML file base on the ID from the database.

|   |   |
|---|---|
| **<SUBMOD.001.003>:** | Get AML File based on ID or get all stored AML files |
| **System requirements covered:** | /LF40/, /LF50/ |
| **Service:** | <ul><li>GET request to get a stored AML file by ID</li></ul> |
| **Interfaces:** | <ul><li>Response as JSend</li></ul> |
| **Endpoint:** | <ul><li>**GET** /file/{id}</li></ul> |
| **External Data:** | <ul><li>Input ID as parameter</li><li>Output JSend</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/blob/master/SOURCE/BACKEND/aml-database-management-api/server.js |

<figure>
  <img width="900" alt="Swagger UI: GET /file/{id}" src="https://elementies.com/images/aml/swaggerui-get-file-id.png">
  <br>
  <figcaption><i>Figure 7 - Swagger UI: GET /file/{id}</i></figcaption>
</figure>

## 5.5. <SUBMOD.001.004>: Edit AML File

This submodule allows to edit an existing AML file.

|   |   |
|---|---|
| **<SUBMOD.001.004>:** | Edit AML File |
| **System requirements covered:** | /LF60/ |
| **Service:** | <ul><li>•	PUT request to update/edit a stored AML file</li></ul> |
| **Interfaces:** | <ul><li>Response as JSend</li></ul> |
| **Endpoint:** | <ul><li>**PUT** /file/{id}</li></ul> |
| **External Data:** | <ul><li>Input request body with updated data and ID as parameter</li><li>Output JSend</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/blob/master/SOURCE/BACKEND/aml-database-management-api/server.js |

<figure>
  <img width="900" alt="Swagger UI: PUT /file/{id}" src="https://elementies.com/images/aml/swaggerui-put-file.png">
  <br>
  <figcaption><i>Figure 8 - Swagger UI: PUT /file/{id}</i></figcaption>
</figure>

## 5.6. <SUBMOD.001.005>: Delete AML File 

The functionality to delete an existing AML file in the database is contained in this submodule.

|   |   |
|---|---|
| **<SUBMOD.001.005>:** | Delete AML File |
| **System requirements covered:** | /LF70/ |
| **Service:** | <ul><li>DELETE request to delete a stored AML file</li></ul> |
| **Interfaces:** | <ul><li>Response as JSend</li></ul> |
| **Endpoint:** | <ul><li>**DELETE** /file/{id}</li></ul> |
| **External Data:** | <ul><li>Input ID as parameter</li><li>Output JSend</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/blob/master/SOURCE/BACKEND/aml-database-management-api/server.js |

<figure>
  <img width="900" alt="Swagger UI: DELETE /file/{id}" src="https://elementies.com/images/aml/swaggerui-delete-file.png">
  <br>
  <figcaption><i>Figure 9 - Swagger UI: DELETE /file/{id}</i></figcaption>
</figure>

**

## 5.7.	<MOD.002>: Database

This module is about the storage. The uploaded AML file needs to be saved in a MongoDB database.

|   |   |
|---|---|
| **<MOD.002>:** | Database |
| **System requirements covered:** | /LF100/ |
| **Service:** | <ul><li>Handle storage</li><li>Sort and filter documents</li><li>Save files in a specified schema</li></ul> |
| **Interfaces:** | - |
| **External Data:** | <ul><li>Output document from MongoDB which needs to be handled in the backend</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/tree/master/SOURCE/BACKEND |

<figure>
  <img width="900" alt="Database File Schema" src="https://elementies.com/images/aml/database-file-schema.png">
  <br>
  <figcaption><i>Figure 10 - Database File Schema</i></figcaption>
</figure>

## 5.8. <MOD.003>: Graphical User Interface (Frontend)

This module specifies and implements the graphical user interface and manages all possible in- and outputs.

|   |   |
|---|---|
| **<MOD.003>:** | Graphical User Interface |
| **System requirements covered:** | /LF80/ |
| **Service:** | <ul><li>Display a graphical user interface to the user</li><li>Handle user input</li><li>Handle all possible outputs, including any kind of occurring exceptions and the handle of JSend and HTTP requests</li></ul> |
| **Interfaces:** | <ul><li>User input</li><li>Well-defined graphical interface</li><li>Paging for stored AML files</li><li>Filtering for stored AML files</li></ul> |
| **External Data:** | <ul><li>REST API JSend Output</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/tree/master/SOURCE/FRONTEND |

<figure>
  <img width="900" alt="GUI Overview" src="https://elementies.com/images/aml/gui-overview.png">
  <br>
  <figcaption><i>Figure 11 - GUI Overview</i></figcaption>
</figure>

## 5.9. <SUBMOD.003.001>: Filtering

This submodule contains the filtering frontend-side.

|   |   |
|---|---|
| **<SUBMOD.003.001>:** | Filtering of existing AML files |
| **System requirements covered:** | /LF60/ |
| **Service:** | <ul><li>Filter the list of the table</li></ul> |
| **Interfaces:** | <ul><li>Filter input to search frontend-side for existing AML files base on ID</li></ul> |
| **External Data:** | <ul><li>Loaded AML files</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/tree/master/SOURCE/FRONTEND/aml-database-management/src/app/pages/general/home |

<figure>
  <img width="900" alt="GUI Filtering" src="https://elementies.com/images/aml/gui-filtering.jpg">
  <br>
  <figcaption><i>Figure 12 - GUI Filtering</i></figcaption>
</figure>

## 5.10. <SUBMOD.003.002>: Paging 

This submodule specified the paging for the existing AML files.

|   |   |
|---|---|
| **<SUBMOD.003.002>:** | Paging |
| **System requirements covered:** | /LF70/ |
| **Service:** | <ul><li>Define how many items should be shown on the current page</li></ul> |
| **Interfaces:** | <ul><li>Drop-down to select how many items should be shown per page</li></ul> |
| **External Data:** | <ul><li>Loaded AML files</li></ul> |
| **Storage location:** | https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/tree/master/SOURCE/FRONTEND/aml-database-management/src/app/pages/general/home |

<figure>
  <img width="900" alt="GUI Paging" src="https://elementies.com/images/aml/gui-paging.jpg">
  <br>
  <figcaption><i>Figure 13 - GUI Paging</i></figcaption>
</figure>

# 6. Technical Concepts

## 6.1. Persistence

One part of this project is to convert an AML file into JSON to be stored in a database. Data persistence is relevant for this kind of project.

## 6.2. User Interface 

Users can access the conversion REST API via HTTP requests. This option is specified in the module specification for the Graphical User Interface (frontend).

## 6.3. Ergonomics

The graphical user interface will follow the standard ergonomic design patterns with the help of Angular Material. 
For example, the font size should be large enough so the user experience is satisfying and the everything should be easy to use.

## 6.4. Communication with other IT-Systems

A developer can implement the REST API in their own software to interact with other IT-Systems. In addition to that, users can use the REST API to convert their files via GUI, so no other communication is needed.

## 6.5. Deployment

The REST API and GUI will be deployed on a server.

## 6.6. Data Validation

Before a conversion can take place, the input file needs to be correct (an .aml file) to ensure a conversion to JSON is possible. This is archived with a form.

## 6.7. Exception Handling

When the input file is correct the user needs to click on the button “upload”. If the REST API throws errors, everything will be shown to the user via an own implemented error handling service.

## 6.8. Inernationalisation

The main language of the GUI is English and German. It is managed with npm package ngx-translate. If any other language is needed, it can be implemented easily with an additional .json file with translation keys in it.

## 6.9. Testability

The software is composed of different modules. These modules are tested separately. To receive an overview about the system tests, the system test plan provides more information, and the system test report contains all the results.

## 6.10. Availability

The program and code can be cloned via GitHub.

# 7. Figures
* [Figure 1 - Architectural Model](#1-Introduction)
* [Figure 2 - Component Diagram](#1-Introduction)
* [Figure 3 - Systemdesign](#1-Introduction)
* [Figure 4 - Swagger UI: REST API Endpoints](#1-Introduction)
* [Figure 5 - Swagger UI: GET /file](#1-Introduction)
* [Figure 6 - Swagger UI: POST /file](#1-Introduction)
* [Figure 7 - Swagger UI: GET /file/{id}](#1-Introduction)
* [Figure 8 - Swagger UI: PUT /file/{id}](#1-Introduction)
* [Figure 9 - Swagger UI: DELETE /file/{id}](#1-Introduction)
* [Figure 10 - Database File Schema](#1-Introduction)
* [Figure 11 - GUI Overview](#1-Introduction)
* [Figure 12 - GUI Filtering](#1-Introduction)
* [Figure 13 - GUI Paging](#1-Introduction)

