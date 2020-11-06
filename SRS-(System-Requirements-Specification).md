# Changelog
| Version       | Date          | Author         | Comment                    |
| ------------- |---------------|----------------|----------------------------------------------|
| 0.1      | 16.10.2020    | Namid Marxen   | created                    |
| 0.2      | 24.11.2020    | Namid Marxen   | added use cases            |
| 0.3 | 02.11.2020    | Namid Marxen   | added Product Requirements |
| 0.4 | 04.11.2020    | Namid Marxen   | added Product Data |
| 0.5 | 05.11.2020    | Namid Marxen   | complete overhaul |

# Introduction
This software is targeted at users, who want to manage all their AML files in one place, to make them easily accessible and saved securely on a database. The finished product should allow engineers to share and access their AML documents with others. The files are selected from the user’s computer and then uploaded with a web-interface. As we are implementing the product as a web application, the product will be accessible anywhere, from any web-capable end device. The process of finding existing documents and uploading your own doc-uments should be fast and easy, even for non-engineers. Therefore, our target-group are not only engineers, but any person who wishes to inspect and understand AML documents. This is why a user-friendly web-interface is important for this project.

It is the goal of this project to develop a web application that allows the user to perform the **CRUD** (Create, Read, Update, Delete) operations on AML files. These functions must be ac-cessible in the graphical user interface in form of the web application. To achieve this, the user will see a list of all files in the database where he can click on one of the files, to per-form to either delete, edit or download the entry. He also has the ability to upload files to the database and search for existing entries with an ID-based search field.

## Product Environment
The frontend should be implemented with Angular. The Backend should be implemented with ExpressJS and NodeJS. A MongoDB database should be used to store the AML docu-ments in JSON format. 
As AML is based on XML and MongoDB is only able to store JSON files. It is necessary to model and implement a conversion function for our AML documents from and to the JSON format. 

**A**utomation **M**arkup **L**anguage (AML) is an XML based data format to store and share engi-neering data about parts of production plants. These objects can consist of multiple other objects and be part of a larger assembly of objects. For example, an AML document can de-scribe a screw, a claw, a robot or a complete manufacturing cell in different levels of detail. [3]

In simple terms, NodeJS is a JavaScript free and open source cross-platform for server-side programming that allows users to build network applications quickly. The runtime is intend-ed for use outside of a browser context (i.e. running directly on a computer or server OS). As such, the environment omits browser-specific JavaScript APIs and adds support for more tra-ditional OS APIs including HTTP and file system libraries. [4]

ExpressJS is the most popular Node web framework and is the underlying library for several other popular Node web frameworks. It provides mechanisms to write handlers for requests with different HTTP verbs at different URL paths (routes), to integrate with “view” rendering engines in order to generate responses by inserting data into templates, to set common web application settings like the port to use for connection, and the location of template that are used for rendering the response and to add additional request processing “middleware” at any point within the request handling pipeline. [5] [6]

Angular is a TypeScript based front-end framework which is published as open source soft-ware. This framework has been around for almost 10 years and since then countless adapta-tions have been made. The three pillars of Angular are TypeScript, RxJS and Zone.js. [1]

MongoDB is a document-oriented NoSQL database used for high volume data storage. In-stead of using tables and rows as in the traditional relational databases, MongoDB makes use of collections and documents. Documents consist of key-value pairs which are the basic unit of data in MongoDB. [2]

## Use Cases
This project will be implemented with a graphical user interface. 
The user will have the ability to access the graphical user interface and upload Automa-tionML files in XML format, which will be saved into a database. He can then download, edit and delete the entries through the web-page. The user can also search for a saved file based on the ID.


