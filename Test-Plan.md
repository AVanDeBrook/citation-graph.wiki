# Test Plan for Citation Graph

### Team Members:
* Aaron Van De Brook
* Corrina Del Greco
* Luis Mora
* Samantha Shultz
* Sultan Alteneiji

| Version/Author      | Date |
|    :----:   |    :----:   |
| 1.0      | 3.11.21      |

### 1. Introduction
#### 1.1 Purpose
This document is a test plan for Citation Graph System Testing, produced by the Scrum team, doubling as the System Testing team.  It describes the testing strategy and approach to testing the team will use to verify that the application meets the established requirements of the business prior to release.
#### 1.2 Objectives

* Meets the requirements, specifications and the Business rules.
* Supports the intended business functions and achieves the required standards.
* Satisfies the Entrance Criteria for User Acceptance Testing.

### 2. Functional Scope
The Modules in the scope of testing for the Citation Graph System Testing are mentioned in the document attached in the following path:
* LaTex Parser
* BibTex Parser
* Writer
* Server side
* Homepage GUI
* Forms GUI
* Doxygen GUI

### 3. Overall Strategy and Approach
#### 3.1 Testing Strategy
Citation Graph System Testing will include testing of all functionalities that are in scope (Refer Functional Scope Section) identified. System testing activities will include the testing of new functionalities, modified functionalities, screen level validations, work flows, functionality access, testing of internal & external interfaces. 

#### 3.2 System Testing Entrance Criteria
In order to start system testing, certain requirement must be met for testing readiness. The readiness can be classified into: 
* A story card has been implemented
* The demo criteria is believed by the developer to be complete enough for testing

#### 3.3 Testing Types
##### 3.3.1 Usability Testing
User interface attributes, cosmetic presentation and content will be tested for accuracy and general usability. The goal of Usability Testing is to ensure that the User Interface is comfortable to use and provides the user with consistent and appropriate access and navigation through the functions of the application (e.g., access keys, consistent tab order, readable fonts etc.)

##### 3.3.2 Functional Testing
The objective of this test is to ensure that each element of the component meets the functional requirements of the business as outlined in the:
* Functional Requirements
* Other functional documents produced during the course of the project i.e. resolution to issues/change requests/feedback

### 4. Execution Plan 
The execution plan will detail the test cases to be executed. The Execution plan will be put together to ensure that all the requirements are covered. The execution plan will be designed to accommodate some changes if necessary, if testing is incomplete on any day. All the test cases of the projects under test in this release are arranged in a logical order depending upon their inter dependency. 

| Module | No. | Test Case Description | Action/Input | Expected Response |
| ------ | ---- | -------------------- | ------------ | ----------------- |
| LaTex Parser | 1 | Input LaTex file | Input .tex file | File is accepted |
| BibTex Parser | 2 | Input BibTex file | Input .bib file | File is accepted |
| LaTex/BibTex Parser | 3 | Input invalid file | Input file that is not .tex or .bib (like .txt or .pdf) | Error notification appears |
| Doxygen GUI | 4 | View paper titles graphed | Input .tex and .bib files | Nodes are paper names |
| Doxygen GUI | 5 | View references graphed | Input .tex and .bib files | Connections references between papers |
| Doxygen GUI | 6 | View paper attributes | Input .tex and .bib files | GUI shows identifier and value (ie. author, Corrina) |
| Forms GUI | 7 | Add paper attribute | Type paper attribute into UI | Change reflects in UI |
| Forms GUI | 8 | Modify paper attribute | Type paper attribute into UI | Change reflects in UI |
| Forms GUI | 9 | Update reference | Change which paper a paper references | Change reflects in UI |
| Doxygen GUI | 10 | Update paper title | Change paper title attribute | Change reflects in graph UI |
| Forms GUI | 11 | Enter special character unicode character | Type special character inot UI | Error notification appears |
| Server side | 12 | Open app in the browser | Open app in the browser | App opens in the browser |
| All | 13 | Open app on Linux | Open app on Linux | App opens |
| All | 14 | Open app on Windows | Open app on Windows | App opens |

### 5. Traceability Matrix & Defect Tracking
#### 5.1 Traceability Matrix
List of requirement, corresponding test cases

| Requirement | Test Case |
| ----------- | --------- |
| FR1 | 1, 2 |
| FR2 | 3 |
| FR3 | 4, 5 |
| FR4 | 6 |
| FR5 | 6 |
| FR6 | 7 |
| IR1 | 1 |
| IR2 | 2 |
| IR3 | 8, 10 |
| IR4 | 9 |
| IR5 | 8 |
| IR6 | 10 |
| IR7 | 3 |
| PER1 | 12 |
| PER2 | 13, 14 |

### 6. Environment
The System Testing Environment will be used for System Testing.

### 7. Assumptions
Define test plan assumptions.

### 8. Risks and Contingencies
Define risks and contingencies.