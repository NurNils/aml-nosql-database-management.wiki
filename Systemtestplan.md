# Contents
* [Changelog](#1-Changelog)
* [Scope](#2-Sope)
* [Definitions](#3-Definitions)
* [Product Names and Attributes](#4-Product-Names-and-Attributes)
* [Features](#5-features)
* [Test Preparation Strategies](#6-Test-Preparation-and-Execution-Strategies)
* [Test Equipment](#7-Test-Equipment)
* [Test Schedule](#8-Test-Schedule-and-Planning)
* [Testcases](#9-Testcases)
    * [Testsuite &lt;TS-001&gt; Graphical User Interface>](#TS-001)
        * [&lt;TC-001-001&gt; Name des ersten Testcase](#TC-001-001)
        * [&lt;TC-001-002&gt; Name des zweiten Testcase](#TC-001-002)
    * [Testsuite &lt;TS-002&gt; REST API>] (#TS-002)
        * [&lt;TC-002-001&gt; Name des ersten Testcase](#TC-002-001)
        * [&lt;TC-002-002&gt; Name des zweiten Testcase](#TC-002-002)


# 1. Changelog
| Version  | Date          | Author         | Comment                    |
| -------- |---------------|----------------|----------------------------|
| 0.1      | 16.4.2021    | Johannes Timter   | created                    |

# 2. Scope

The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given.

# 3. Definitions

<b>TC</b> Testcase

<b>TS</b> Testsuite

<b>GUI</b> Graphical User Interface

# 4. Product Names and Attributes

# 5. Features

The following requirements must be verified, as long as they are not classified as “not to be tested”. This table shows the test coverage between functionality and test suites or test cases.
| Requirement-ID| Description| Priority| Testsuite ID|
| -------- |---------------|----------------|----------------------------|
| LF10: Graphical User Interface      | The GUI provides the user with information about the saved files and the ability to edit, delete, download or upload files with the GUI | A   |TS-001|
| LF20: Upload files | Upload local .aml files to the server. | A   | TS-001|
| LF30: Conversion from XML to JSON | Uploaded file is converted to a JSON format, so it can be saved in a MongoDB database. One JSON object contains the entire file content as a string. | A | TS-001|
| LF40: Search for files | -Search for entries by by ID<br>-Filter files by different parameters, e.g. upload date| A | TS-001|
| LF50: List all files | All saved files are listed for the user. Displayed entries provide access to entry-specific functions listed below | A | TS-001|
| LF60: Download files | Download a previously uploaded file through the browser.| A | TS-001|
| LF70: Edit files | Uploaded files can be edited and saved within the browser | A | TS-001|
| LF80: Delete files | Delete uploaded file from server through a confirmation dialog. | A | TS-001|
| LF90: Info Page | The Info page lists and explains the functions of the web interface. | A | TS-001|
| LF100: Database | Files are stored in a MongoDB | A | TS-001|
| LF110: REST API| The User can access the following functions through a REST API: ![REST API](https://github.com/NurNils/TINF19C_Team_5_AML_Database_Management/blob/master/PROJECT/SRS%20(System%20Requirements%20Specification)/assets/rest-api.png "API") | A | TS-002|

# 6. Test Preparation and Execution Strategies

The organisation and preparation of tests will be based on application use cases. We will separate the two  ways the user can interact with the application:
* The Graphical User Interface can be accessed through one of the current popular web browsers and contains all functions documented in the SRS. For the management of AML files we provide the user with many functions such as upload, edit, search, download and deletion of uploaded files. Each of these functions needs to be tested by using equivalence classes that contain expected/valid and unexpected/invalid user input/behavior. In case of valid input we expect the GUI to perform the promised action and leave our database in a consistent state. In case of invalid input we expect the user to receive feedback based in his error.
* The REST Api (as described in LF110) provides access to the most basic functions of our product through the classic REST calls GET, POST, PUT, and DELETE. We need to ensure execution of the functions in case of valid input, and at least the return of the correct HTTP-code in case of invalid user input or a backend error.

Since none of the tests interact or block each other, the tests will be executed in order of documentation.

# 7. Test Equipment

The following equipment is required to execute the tests:
* A PC with Windows 7 or higher
* Installed AutomationML Editor [(Download)](https://www.automationml.org/o.red/uploads/dateien/1581316979-AMLEditor%205.3.3.SetupX64.zip)
* Internet Access and a current version of Google Chrome, Mozilla Firefox or Microsoft Edge
* To test the REST API, the program Postman is required. [(Download)](https://www.postman.com/downloads/)

# 8. Test Schedule and Planning

| Task     | Date | Estimated Time  | Author | Technical Support        |
| -------- |---------------|---------------|----------------|----------------------------|
| Systemtestplan (STP) | 16.4.2021 | 8 hours | Johannes Timter   | -              |
| Module tests (Testssuites) | 17.4.2021 | 5 hours | Johannes Timter   | -              |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Graphical User Interface | 17.4.2021 | 4 hours | Johannes Timter   | Nils-Christopher Wiesenauer              |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REST API | 17.4.2021 | 1 hours | Johannes Timter   | Namid-Fero Marxen        |
| Systemtestreport (STP) | 25.4.2021 | 8 hours | Johannes Timter   | -              |

Deadline for the project is at the end of May 2021. By finishing our Systemtestreport by the end of April we still have an entire Month of time to refactor and correct any detected errors. For the execution of the tests the test-manager will be supported by the system-architect and the product manager.

| Testsuite | Test objective | Testplan Creator  | Testplan Reviewer | Test executor        |Testreport Creator        |
| -------- |---------------|---------------|----------------|----------------------------|----------------|
| TS.GUI| Graphical User Interface | Johannes Timter | Nils-Christopher Wiesenauer   | Johannes Timter, Nils-Christopher Wiesenauer | Johannes Timter |
| TS.REST| REST API | Johannes Timter | Nils-Christopher Wiesenauer   | Johannes Timter, Namid-Fero Marxen | Johannes Timter |

# 9. Testcases

## Testsuite &lt;TS.GUI&gt;: Graphical User Interface> (#TS-001)

### Testcase &lt;TC.GUI.001.F&gt; (Basic verification of GUI)

| Testcase ID: | TC.GUI.001.F|
| -------- |---------------|
| Testcase Name:      | Basic verification of GUI | 
| Requirement ID(s):      | LF10, LF50 | 
| Description:      | The test case verifies that the GUI displays basic information about the uploaded aml files and offers the user access to the baisc functions for aml files |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Install the AML NoSQL Database Manangement on your local machine. Use npm start to start to install the components. Open the GUI by using your preferred browser to open localhost:4200 | Installation and Startup finishes successully. The homepage of the AML NoSQL Database Manangement tool is displayed   |
| 2      | Scroll down the page and take a look at the displayed files that are listed in the table | Every uploaded file is displayed in the table. The following information is displayed about each entry/file in the table: ID, Filename, Filesize in bytes, Upload Data.|
| 3      | Take a look  at the right edge of an entry in the file table | The following buttons should be available to click: Edit, Download, Delete. On hovering over the buttons, a tooltip should show up|

<b>Testdata:</b> none

### Testcase &lt;TC.GUI.002.F&gt; (File upload with valid file)

| Testcase ID: | TC.GUI.002.F|
| -------- |---------------|
| Testcase Name:    | File upload with valid file | 
| Requirement ID(s):      | LF10, LF20 | 
| Description:      | The test case verifies that the system allows the user to upload .aml and .xml files to the database |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Go to the homepage and click the "Upload" button on the top right side.| "Upload file" dialogue window opens|
| 2      | Use the "Datei auswählen" button to open the file selection dialogue.  | File selection dialogue window opens|
| 3      | Here, select an .aml or .xml file and click "open".| "File upload successful" popup opens |

<b>Testdata:</b> none

| Dataset | File | is Valid | 
| -------- |---------------|----------------|
| 1      | Balluff_ProductLibrary_CAEX3_221020.aml | valid |

### Testcase &lt;TC.GUI.003.F&gt; (File upload with invalid file)

| Testcase ID: | TC.GUI.003.F|
| -------- |---------------|
| Testcase Name:    | File upload with invalid file | 
| Requirement ID(s):      | LF10, LF20 | 
| Description:      | The test case verifies that the system doesn't allow the user to upload files other than .aml and .xml files |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Go to the homepage and click the "Upload" button on the top right side.| "Upload file" dialogue window opens|
| 2      | Use the "Datei auswählen" button to open the file selection dialogue.  | File selection dialogue window opens|
| 3      | Here, try to select a file that is not an .aml or .xml file and click "open".| The file dialogue doesn't display any files that aren't|

<b>Testdata:</b> 

| Dataset | File | is Valid | 
| -------- |---------------|----------------|
| 1      | 03_Verzweigungen_Schleifen.pdf | invalid |

### Testcase &lt;TC.GUI.004.F&gt; (Search for files)

| Testcase ID: | TC.GUI.004.F|
| -------- |---------------|
| Testcase Name:    | Search for files | 
| Requirement ID(s):      | LF10, LF40 | 
| Description:      | The test case verifies that the system allows the user to search for uploaded files using the name |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Upload files with the following names: "TINF19C_AML_Library.aml" and Balluff_ProductLibrary_CAEX3_221020.aml | Files are uploaded successfully |
| 2      | Use the "Filter" text field on the top left side of the home screen and enter the given search term  | Results are filtered according to the searchterm |

<b>Testdata:</b> 

| Dataset | Searchterm | is Valid | 
| -------- |---------------|----------------|
| 1      | Library | valid, 2 results |
| 2      | TINF19C_AML_Library.a| valid, 1 results |
| 3      | adasdasdas dqwqwdqwd qwdqw | valid, 0 results |
| 4      | 	Balluff_ProductLibrary_CAEX3_221020.aml | valid, 1 results |
| 5      | 	&lt;empty String&gt; | valid, 2 results |

### Testcase &lt;TC.GUI.005.F&gt; (Download files)

| Testcase ID: | TC.GUI.005.F|
| -------- |---------------|
| Testcase Name:    | Download files | 
| Requirement ID(s):      | LF10, LF50, LF60 | 
| Description:      | The test case verifies that the system allows the user to download files  |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Filter for a file with the following name: "TINF19C_AML_Library.aml" and "Balluff_ProductLibrary_CAEX3_221020.aml" | Expected File is displayed in table |
| 2      | Click the "Download" icon on the right side of the file entry  | The file download starts through the browser |
| 3      | Wait for the download to finish  | The file is downloaded through the browser. "File downloaded successfully" popup appears briefly. |

<b>Testdata:</b> 

| Dataset | File| is Valid | 
| -------- |---------------|----------------|
| 1      | Balluff_ProductLibrary_CAEX3_221020.aml | valid

### Testcase &lt;TC.GUI.006.F&gt; (Edit file save)

| Testcase ID: | TC.GUI.006.F|
| -------- |---------------|
| Testcase Name:    | Edit file save | 
| Requirement ID(s):      | LF10, LF50, LF70 | 
| Description:      | The test case verifies that the system allows the user to edit files  |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Click the "Edit" icon on the right side of a file entry  | The "Edit file" dialogue opens.  |
| 2      | Click on the "Name" field and change the name of the file  | Filename changes within the "Edit file" dialogue |
| 3      | Click on the "content" field and change the content of the file  | The file content changes within the "Edit file" dialogue |
| 4      | Click on the "Upload" button in the bottom right corner  | The changes are uploaded to the database |
| 5      | Open the edited file again in an edit window | The changes that have been applied can be observed |
| 6      | Repeat steps 1-3 | - |
| 7      | Click on the "Cancel" button in the bottom right corner | The "Edit file" dialogue closes and no changes are commited to the database |
| 8      | Open the edited file again in an edit window | Confirm that the changes have not been applied |


<b>Testdata:</b> 

| Dataset | File| is Valid | 
| -------- |---------------|----------------|
| 1      | Balluff_ProductLibrary_CAEX3_221020.aml | valid

### Testcase &lt;TC.GUI.007.F&gt; (Delete files)

| Testcase ID: | TC.GUI.007.F|
| -------- |---------------|
| Testcase Name:    | Delete files | 
| Requirement ID(s):      | LF10, LF50, LF80 | 
| Description:      | The test case verifies that the system allows the user to delete uploaded files  |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Upload a file using the previously described upload function  | The file is uploaded and displayed within the table  |
| 2      | Click on the "Delete" icon of the file  | File is deleted from the database. File disappears from the table. Popup with "File deleted successfully" appears briefly |

<b>Testdata:</b> 

| Dataset | File| is Valid | 
| -------- |---------------|----------------|
| 1      | Balluff_ProductLibrary_CAEX3_221020.aml | valid

### Testcase &lt;TC.GUI.008.F&gt; (Info page)

| Testcase ID: | TC.GUI.008.F|
| -------- |---------------|
| Testcase Name:    | Info page | 
| Requirement ID(s):      | LF10, LF50, LF90 | 
| Description:      | The test case verifies that info page display a short tutorial for the user  |

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | In the navigation bar, click in the "i" Icon  | The "Info und Tutorial" page is displayed. You can see basis instructions on how to use the AML NoSQL Database Manangement site   |

<b>Testdata:</b> none

## Testsuite &lt;TS.REST&gt;: REST API> (#TS-002)

### Testcase &lt;TC.REST.001.F&gt; (Verification of REST API GET calls)

| Testcase ID: | TC.REST.001.F|
| -------- |---------------|
| Testcase Name:      | Verification of REST API GET calls | 
| Requirement ID(s):      | LF110, LF100, LF30 | 
| Description:      | The test case verifies that the REST API GET calls work as documented in the SRS|

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Use the GUI to upload two files | Two files are uploaded and visible in the table in the home page|
| 2      | Open Postman and send the following GET request: localhost:3000/file | Verify that the two files that are present in the database are returned in the format as seen below, along with HTTP-Code 200. |
| 3      | Open Postman and send the following GET request: localhost:3000/file?id=0 | Verify that only the first uploaded file is returned in the format below, along with HTTP-Code 200. |


```javascript
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "_id": "607ac61fa343b421f0dd2f7c",
            "name": "TINF19C_AML_Library.aml",
            "date": "2021-04-17T11:27:27.044Z",
            "size": 202301
        }
    ]
}
```

### Testcase &lt;TC.REST.002.F&gt; (Verification of REST API DELETE call)

| Testcase ID: | TC.REST.002.F|
| -------- |---------------|
| Testcase Name:      | Verification of REST API DELETE call | 
| Requirement ID(s):      | LF110, LF100, LF30 | 
| Description:      | The test case verifies that the REST API DELETE call works as documented in the SRS|

<b>Test Steps:</b> 

| Step | Action| Expected Result|
| -------- |---------------|----------------|
| 1      | Use the GUI to upload two files | Two files are uploaded and visible in the table in the home page|
| 2      | Open Postman and send the following GET request: localhost:3000/file | Verify that the two files that are present in the database are returned in the format as seen below, along with HTTP-Code 200. |
| 3      | Send send the following DELETE request: localhost:3000/file?id=0 | Verify that the deleted file is returned in the format below, along with HTTP-Code 200. |
| 2      | Send the following GET request: localhost:3000/file | Verify only the not deleted file is returned in the format as seen below, along with HTTP-Code 200. |