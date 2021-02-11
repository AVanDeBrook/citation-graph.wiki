# Software Requirements Specification for Citation Graph

### Team Members:
* Aaron Van De Brook
* Corrina Del Greco
* Luis Mora
* Samantha Shultz
* Sultan Alteneiji

| Version/Author      | Date |
|    :----:   |    :----:   |
| 1.0      | 2.11.2021      |

## Table of Contents
* [**Introduction**](#section-1-introduction)
  * [System to be Produced](#system-to-be-produced)
* [**Definitions, Acronyms, and Abbreviations**](#definitions-acronyms-and-abbreviations)
* [**Product Overview**](#section-2-product-overview)
  * [Assumptions](#assumptions)
  * [Stakeholders](#stakeholders)
  * [Use Case Diagram](#use-case-diagram)
  * [Use Case Descriptions](#use-case-descriptions)
* [**Specific Requirements**](#section-3-specific-requirements)
  * [Functional Requirements](#31-functional-requirements)
  * [Interface Requirements](#32-interface-requirements)
  * [Physical Environment Requirements](#33-physical-environment-requirements)
  * [User and Human Factors Requirements](#34-user-and-human-factors-requirements)
  * [Documentation Requirements](#35-documentation-requirements)
  * [Data Requirements](#36-data-requirements)
  * [Resource Requirements](#37-resource-requirements)
  * [Security Requirements](#38-security-requirements)
  * [Quality Assurance Requirements](#39-quality-assurance-requirements)
* [**Supporting Material**](#section-4-supporting-material)

### Section 1: Introduction

#### System to be Produced
The product to be produced is a web-based tool with which a user can input research papers, view graphs of the citations, and add necessary info. 

### Definitions, Acronyms, and Abbreviations
* Attribute - A piece of metadata about a research paper.
* BibTeX - A bibliography system/format meant to be used as an extension to LaTeX
* Doxygen - A tool for generating software reference documentation
* LaTeX - A typesetting system/format for writing papers and documentation

### Section 2: Product Overview

#### Assumptions
Assume all the necessary software and dependencies are available (either for installation by the user or to be packaged with the final product). The user will have the LaTeX form of their paper available and is able to input extra relevant information about the paper as needed.

#### Stakeholders
* Customer: Jianhua Liu
  * The customer's interest is to help bolster research efforts by filling in gaps left by other products that provide a similar service to ours.
* Product Owner: David Jefts

#### Use Case Diagram
TODO.
#### Use Case Descriptions
* Use Case 1: TODO.
* Use Case 2: TODO.

### Section 3: Specific Requirements

< TODO REMOVE copy requirement template from here >

| No. | XXX |
| --- | --- |
| Statement | The ___ shall ___. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

#### 3.1 Functional Requirements

| No. | FR1 |
| --- | --- |
| Statement | The user shall be able to input a research paper in the LaTeX typesetting format. It may also use BibTeX for bibliographies, citations, and references. |
| Source | The customer. |
| Dependency | IR1. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The inputted file is stored by the system. |
| Revision History | Created version 1.0. |

| No. | FR2 |
| --- | --- |
| Statement | The user shall be notified if their research paper failed to be input. |
| Source | The development team. |
| Dependency | FR1, IR1. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | A paper in an invalid format (e.g. docx, pdf, etc.) will be input and the program will inform/notify the user of its failure to analyze the document. |
| Revision History | Created version 1.0. |

| No. | FR3 |
| --- | --- |
| Statement | The software shall display a graph which represents how one paper interacts with or references other papers. |
| Source | The customer. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Multiple papers are inputted and a graph is shown with nodes representing papers and connections representing references. |
| Revision History | Created version 1.0. |

| No. | FR4 |
| --- | --- |
| Statement | A paper's attribute shall consist of an identifier and a value (i.e. author, "Corrina"). |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | An attribute with identifier and value is associated with an inputted paper. |
| Revision History | Created version 1.0. |

| No. | FR5 |
| --- | --- |
| Statement | The software shall display a paper's attributes, such as its author(s), publication date, title, source, etc (to be added later). |
| Source | The customer. |
| Dependency | FR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The webpage will show the paper's attributes either on the graph node, a sidebar, or both. |
| Revision History | Created version 1.0. |

| No. | FR6 |
| --- | --- |
| Statement | The user shall be able to add additional attributes to an existing paper or papers. |
| Source | The customer. |
| Dependency | FR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Affirm that an attribute created after the paper was initially provided the program is present upon its input by the user. Also, ensure that this new attribute is persistent upon reloading the program or refreshing the web page. |
| Revision History | Created version 1.0. |

#### 3.2 Interface Requirements

| No. | IR1 |
| --- | --- |
| Statement | The program shall accept files in LaTeX format with a '.tex' file extension. |
| Source | Development team. |
| Dependency | FR1, FR2. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | A file with an extension other than .tex or .bib inputted will cause a notification of failure. |
| Revision History | Created: v1.0. |

| No. | IR2 |
| --- | --- |
| Statement | The program shall accept files in BibTex format with a '.bib' file extension. |
| Source | Development team. |
| Dependency | FR1, FR2. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | A file with an extension other than .tex or .bib inputted will cause a notification of failure. |
| Revision History | Created: v1.0. |

| No. | IR3 |
| --- | --- |
| Statement | The citation graph shall update when attributes are changed or modified. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The new paper name shows on the webpage after update. |
| Revision History | Created version 1.0. |

| No. | IR4 |
| --- | --- |
| Statement | The outputted citation graph shall regenerate upon update to the reference connections. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The new graph connection shows on the webpage after update. |
| Revision History | Created version 1.0. |

| No. | IR5 |
| --- | --- |
| Statement | The paper attribute list shall update upon modification. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The new attribute(s) show on the webpage after update. |
| Revision History | Created version 1.0. |

| No. | IR6 |
| --- | --- |
| Statement | Paper attributes shall be primarily ASCII characters in the UTF-8 encoding format. Any special unicode characters shall either be rejected by the program or not be expected to convert or display properly. |
| Source | Development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | An attempt to add an attribute with a special symbol fails, resulting in some kind of notification to the user. |
| Revision History | Created version 1.0. |

| No. | IR7 |
| --- | --- |
| Statement | TODO The inputted (paper attribute) shall be (type). Ex: The inputted paper attribute author should be a String of less than 50 characters. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

#### 3.3 Physical Environment Requirements
< TODO REMOVE Describe the environment in which the system must operate. Physical environment requirements include: type of equipment/environment on which the system must run, location of the equipment, environmental considerations: temperature, humidity >

| No. | PER1 |
| --- | --- |
| Statement | The software shall be accessible through a web browser. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manual check. |
| Revision History | Created version 1.0. |

| No. | PER2 |
| --- | --- |
| Statement | The software shall not depend on which operating system is used. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manual check. |
| Revision History | Created version 1.0. |

#### 3.4 User and Human Factors Requirements
< TODO REMOVE Describe the users and their constraints: What different types of users must the system support? What is the skill level of each type of user? What type of training and documentation must be provided for each user? Do any users require special accommodations (large font size, ...) Must the system detect and prevent misuse? If so, what types of potential misuse must the system detect and prevent? >

| No. | UHR |
| --- | --- |
| Statement | The ___ shall ___. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

#### 3.5 Documentation Requirements
< TODO REMOVE Describe what documentation is required: on-line, printed, or both? what is the assumed skill level of the audience of each component of documentation? >

| No. | DoR |
| --- | --- |
| Statement | The public shall be able to access the System Requirements Specification on the Citation Graph GitHub wiki. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manually check. |
| Revision History | Created version 1.0. |

| No. | DoR |
| --- | --- |
| Statement | The public shall be able to access the System Design Document on the Citation Graph GitHub wiki. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manually check. |
| Revision History | Created version 1.0. |

| No. | DoR |
| --- | --- |
| Statement | The public shall be able to access the Test Plan on the Citation Graph GitHub wiki. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manually check. |
| Revision History | Created version 1.0. |

| No. | DoR |
| --- | --- |
| Statement | Each class of the software code shall have a JavaDoc header. TODO JavaDoc? Yes/no? |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manually check. |
| Revision History | Created version 1.0. |

| No. | DoR |
| --- | --- |
| Statement | Each method of the software code shall have a JavaDoc. TODO JavaDoc? Yes/no? |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manually check. |
| Revision History | Created version 1.0. |

| No. | DoR |
| --- | --- |
| Statement | Versions of the system shall be documented through GitHub. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manually check. |
| Revision History | Created version 1.0. |

#### 3.6 Data Requirements
< TODO REMOVE Describe any data calculations: what formula will be used? to what degree of precision must the calculations be made? Describe any retained data requirements: exactly what must be retained? >

| No. | DR |
| --- | --- |
| Statement | The ___ shall ___. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

#### 3.7 Resource Requirements
< TODO REMOVE Describe the system resources: skilled personnel required to build, use, and maintain the system? physical space, power, heating, air conditioning, schedule? funding? hardware/software/tools? >

| No. | RR |
| --- | --- |
| Statement | The software shall rely on Doxygen as a resource. |
| Source | The customer. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

#### 3.8 Security Requirements
< TODO REMOVE Describe any security requirements: must access to the system or information be controlled? must one user's data be isolated from others? how will user programs be isolated from other programs and from the operating system? how often will the system be backed up? must the backup copies be stored at a different location? should precautions be taken against fire, water damage, theft, ...? what are the recovery requirements? >

| No. | SR |
| --- | --- |
| Statement | The ___ shall ___. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

#### 3.9 Quality Assurance Requirements
< TODO REMOVE Describe quality attributes: What are the requirements for reliability, availability, maintainability, security, portability ...? How must these quality attributes be demonstrated? Must the system detect and isolate faults? If so, what types of faults? Is there a prescribed mean time between failures? Is there a prescribed time the system must be available? Is there a maximum time allowed for restarting the system after a failure? What are the requirements for resource usage and response times?>

| No. | QA |
| --- | --- |
| Statement | The ___ shall ___. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | TODO. |
| Revision History | Created version 1.0. |

### Section 4: Supporting Material
* < TODO REMOVE Here is where you put all your analysis work from which you derived the above requirements. It may include UML or other diagrams, notes, memos, etc.)
* TODO.