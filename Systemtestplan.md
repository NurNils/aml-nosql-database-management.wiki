# Contents
* [Changelog](#1-Changelog)
* [Scope](#2-Sope)
* [Definitions](#3-Definitions)
* [Product Names and Attributes](#4-Product-Names-and-Attributes)
* [Features](#5-features)
* [Test Preparation Strategies](#6-Test-Preparation-Strategies)
* [Test Execution Strategies](#7-Test-Execution-Strategies)
* [Test Equipment](#8-Test-Equipment)
* [Test Schedule](#9-Test-Schedule)
* [Test Planning](#10-Test-Planning)
* [References/Standards](#11-References/Standards)
* [Testcases](#12-Testcases)
    * [Testsuite &lt;TS-001&gt; DD2AML Database>](#TS-001)
        * [&lt;TC-001-001&gt; Name des ersten Testcase](#TC-001-001)
        * [&lt;TC-001-002&gt; Name des zweiten Testcase](#TC-001-002)
    * [Testsuite &lt;TS-002&gt; DD2AML REST API>] (#TS-002)
        * [&lt;TC-002-001&gt; Name des ersten Testcase](#TC-002-001)
        * [&lt;TC-002-002&gt; Name des zweiten Testcase](#TC-002-002)
    * [Testsuite &lt;TS-003&gt; Graphical User Interface>](#TS-003)
        * [&lt;TC-003-001&gt; Name des ersten Testcase](#TC-003-001)
        * [&lt;TC-003-002&gt; Name des zweiten Testcase](#TC-003-002)


# 1. Changelog
| Version  | Date          | Author         | Comment                    |
| -------- |---------------|----------------|----------------------------|
| 0.1      | 16.4.2021    | Johannes Timter   | created                    |

# 2. Scope

The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given.

# 3. Definitions

<b>TC</b> Testcase

<b>TS</b> Testsuite

# 4. Product Names and Attributes

# 5. Features

The following requirements must be verified, as long as they are not classified as “not to be tested”. This table shows the test coverage between functionality and test suites or test cases.
| Requirement-ID| Description| Priority| Testsuite ID|
| -------- |---------------|----------------|----------------------------|
| LF10: Graphical User Interface      | The GUI provides the user with information about the saved files and the ability to edit, delete, download or upload files with the GUI. | A   |TS-001|
| LF20: Upload files | The user should have the ability to upload files that are saved locally on the computer of the user with the help of a browser and the graphical user interface. The system should be able to detect if the chosen file is an .aml file and only allow to upload AML files.| A   | TS-001|
| LF30: Conversion from XML to JSON | Uploaded file is converted to a JSON format, so it can be saved in a MongoDB database. One JSON okbject contains the entire file content as a string. | A | TS-001|
| LF40: Search for files | -Search for entries by by ID<br>-Filter files by different parameters, e.g. upload date    | A   | TS-001|




# 6. Test Preparation Strategies

# 7. Test Execution Strategies

# 8. Test Equipment

# 9. Test Schedule

# 10. Test Planning

# 11. References/Standards

# 12. Testcases

## Testsuite 1 (#TS-001)

## Testsuite 2 (#TS-002)

## Testsuite 3 (#TS-003)