# Software Requirements Specification for Citation Graph

### Team Members:
* Aaron Van De Brook
* Corrina Del Greco
* Luis Mora
* Samantha Shultz
* Sultan Alteneiji

| Version/Author      | Date |
|    :----:   |    :----:   |
| 1.0      | 2.8.2021      |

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
< TODO REMOVE Include one paragraph to identify the product(s) to be produced. Refer the reader to the reference documents for more information. >
The product to be produced is a web-based tool with which a user can input research papers, view graphs of the citations, and add necessary info. Refer to the reference documents for more information.

### Definitions, Acronyms, and Abbreviations
* < TODO REMOVE Include any that are needed to read this document or "none" if document is self-explanatory and no acronyms or abbreviations will be used >
* Doxygen - A tool for generating software reference documentation.

### Section 2: Product Overview

#### Assumptions
* < TODO REMOVE List all the assumptions the developers are making. For example: assumptions about other systems this product will interface with; assumptions about the technological environment in which the product will operate (how much memory, what type of processor, ...); assumptions about availability and capability of COTS, GOTS, or other re-used products >
* It is assumed that Doxygen is available.

#### Stakeholders
< TODO REMOVE A stakeholder is anyone who has an interest in the system to be developed. For example, the customer, the various classes of users, applicable regulatory agencies, ... List each category of stakeholder and give a phrase or a sentence to describe their interest or concerns >
* Customer, Jianhua Liu: The interests of the customer include TODO. The concerns of the customer include TODO.
* General user: The interests of the general user include TODO. The concerns of the general user include TODO.

#### Use Case Diagram
TODO.
#### Use Case Descriptions
* Use Case 1: TODO.
* Use Case 2: TODO.

### Section 3: Specific Requirements

< TODO REMOVE copy requirement template from here >

| No. | XXX |
| --- | --- |
| Statement | The "shall" statement of the requirement |
| Source | Source of the requirement |
| Dependency | List each other requirement on which satisfaction of this requirement depends (may be "None") |
| Conflicts | List each other requirements with which this requirement conflicts (may be "None") |
| Supporting Material | List any supporting diagrams, lists, memos, etc. |
| Evaluation Method | How can you tell if the completed system satisfies this requirement? |
| Revision History | Who, when, what |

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
< TODO REMOVE Describe the fundamental actions that the system must perform. Functional requirements can be partitioned into subfunctions or subprocesses. Note: the System design partition does not have to correspond with the functional requirements partition. Functional requirements include: validity checks on the inputs, exact sequence of operations, responses to abnormal situations, relationship of outputs to inputs, input/output sequences, formulas for input to output conversion, etc. >

| No. | FR |
| --- | --- |
| Statement | The user shall be able to input a research paper that has associated LaTex and BibTex files. |
| Source | The customer. |
| Dependency | IR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The inputted file is stored by the system. |
| Revision History | Created version 1.0. |

| No. | FR |
| --- | --- |
| Statement | The user shall be notified if their research paper failed to be input. |
| Source | The development team. |
| Dependency | FR, IR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The notification appears and states the reason for failure. |
| Revision History | Created version 1.0. |

| No. | FR |
| --- | --- |
| Statement | The software shall display a citation graph. |
| Source | The customer. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Multiple papers are inputted and a citaiton graph is shown with nodes representing papers and connections representing references. |
| Revision History | Created version 1.0. |

| No. | FR |
| --- | --- |
| Statement | A paper's attribute shall consist of a identifier and a value (ie. author, "Corrina"). |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | An attribute with identifier and value is associated with an inputted paper. |
| Revision History | Created version 1.0. |

| No. | FR |
| --- | --- |
| Statement | The software shall display a paper's attributes. |
| Source | The customer. |
| Dependency | FR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | A webpage displays the attribute list for an inputted paper. |
| Revision History | Created version 1.0. |

| No. | FR |
| --- | --- |
| Statement | The user shall be able to add an attribute to a paper's list of attribtues. |
| Source | The customer. |
| Dependency | FR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | An attribute created by the user after the time of inputting the paper is a part of the paper's attribute list. |
| Revision History | Created version 1.0. |

#### 3.2 Interface Requirements
< TODO REMOVE Describe the interactions of the system with other entities. Interface requirements include a precise description of the protocol for each interface: what data items are input, what data items are output, what is the data type, the format, and the possible range of values for each data item? (i.e. what is the "domain" of this data item?) how accurate must each data item be? how often will each data item be received or sent? timing issues (synchronous/asynchronous), how many will be received or sent in a particular time period? how accurate must the data be? >

| No. | IR |
| --- | --- |
| Statement | The inputed research paper shall have an extension of .tex or .bib. |
| Source | The development team. |
| Dependency | FR. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | A file with an extension other than .tex or .bib inputted will cause a notification of failure. |
| Revision History | Created version 1.0. |

| No. | IR |
| --- | --- |
| Statement | The outputted citation graph shall regenerate upon update to the paper names. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The new paper name shows on the webpage after update. |
| Revision History | Created version 1.0. |

| No. | IR |
| --- | --- |
| Statement | The outputted citation graph shall regenerate upon update to the reference connections. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The new graph connection shows on the webpage after update. |
| Revision History | Created version 1.0. |

| No. | IR |
| --- | --- |
| Statement | The outputted paper attribute list shall regenerate upon update. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | The new attribute(s) show on the webpage after update. |
| Revision History | Created version 1.0. |

| No. | IR |
| --- | --- |
| Statement | Paper attributes shall not contain special symbols. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | An attempt to add an attribute with a special symbol fails. |
| Revision History | Created version 1.0. |

| No. | IR |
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

| No. | PER |
| --- | --- |
| Statement | The software shall be accessible through a web browser. |
| Source | The development team. |
| Dependency | None. |
| Conflicts | None. |
| Supporting Material | None. |
| Evaluation Method | Manual check. |
| Revision History | Created version 1.0. |

| No. | PER |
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