# System Design Document for Citation Graph

### Team Members:
* Aaron Van De Brook
* Corrina Del Greco
* Luis Mora
* Samantha Shultz
* Sultan Alteneiji

| Version/Author      | Date |
|    :----:   |    :----:   |
| 1.0      | 02.17.2021      |

## ***Table of Contents***
[**1. Introduction**](#1-introduction)
   - [**1.1 Purpose and Scope**](#11-purpose-and-scope)
   - [**1.2 Project Executive Summary**](#12-project-executive-summary)
     - [**1.2.1 System Overview**](#121-system-overview)
     - [**1.2.2 Design Constraints**](#122-design-constraints)
     - [**1.2.3 Future Contingencies**](#123-future-contingencies)
   - [**1.3 Document Organization**](#13-document-organization)
   - [**1.4 Project References**](#14-project-references)
   - [**1.5 Glossary**](#15-glossary)

[**2. System Architecture**](#2-system-architecture) 
   - [**2.1 System Software Architecture**](#21-system-software-architecture) 
   - [**2.2 Internal Communications Architecture**](#22-internal-communications-architecture) 

[**3. Human-Machine Interface**](#3-human-machine-interface)
   - [**3.1 Inputs**](#31-inputs)
   - [**3.2 Outputs**](#32-outputs)

[**4. Detailed Design**](#4-detailed-design)
   - [**4.1 Software Detailed Design**](#41-software-detailed-design)
   - [**4.2 Internal Communications Detailed Design**](#42-internal-communications-detailed-design)

[**5. External Interfaces**](#5-external-interfaces)
   - [**5.1 Interface Architecture**](#51-interface-architecture)
   - [**5.2 Interface Detailed Design**](#52-interface-detailed-design)

[**6. System Integrity Controls**](#6-system-integrity-controls)

# System Design Document

_Overview_
_The System Design Document describes the system requirements, operating environment, system and subsystem architecture, files and database design, input formats, output layouts, human-machine interfaces, detailed design, processing logic, and external interfaces._

## ***1. Introduction***
### 1.1 Purpose and Scope

 The purpose of the project is to design a tool which a user can use to see the dependencies between a paper and its references. The user will be able to view the dependencies of the papers and will be able to edit any information that the database contains. Every paper added will contribute to the information in the database used for information look-ups.

### 1.2 Project Executive Summary
  
  The project relies on various different software and frameworks. Doxygen, HTML, CSS, C, LaTex, and BibTex are all being used to create the tool. The project will be be undertaken within 3 sprints. The first sprint will mostly consist of research to be able to decide which method will be used to approach the creation of the tool. 

#### 1.2.1 System Overview

  The system will accept papers that contain references in the .tex format and output a visual dependency graph that shows the dependencies between the paper and its references. 

#### 1.2.2 Design Constraints

  The system is limited by the languages that Doxygen can interpret into graphs. The team will have to choose whether to extend Doxygen's functionality to interpret .tex files, or they will have to create a tool that translates .tex files to a language that Doxygen understands.  

#### 1.2.3 Future Contingencies

  Doxygen includes default layouts to display the graphical information. Editing the layouts is not possible; however, to display edited information, a custom layout will be better. The team will have to determine whether or not they create a tool to handle the GUI functionality extension.

### 1.3 Document Organization

  This System Design Document is organized into six sections, including this introduction section. Following this, the document will go over the system architecture, the human-machine interface, the software and internal communications design, external interfaces, and the system integrity controls

### 1.4 Project References
  * [System Requirements Specification Document](https://github.com/AVanDeBrook/c-citation-graph/wiki/SRS)

### 1.5 Glossary
  * .tex, LaTex
  * BibTex

## ***2. System Architecture*** 
TODO.
### 2.1 System Software Architecture
TODO.
### 2.2 Internal Communications Architecture
TODO.

## ***3. Human-Machine Interface***
TODO.
### 3.1 Inputs
TODO.
### 3.2 Outputs
TODO.

## ***4. Detailed Design***
### 4.1 Software Detailed Design
TODO.
![Design Flow Chart](https://github.com/AVanDeBrook/citation-graph/blob/main/wiki/DesignFlowChart.png)
### 4.2 Internal Communications Detailed Design
TODO.

## ***5. External Interfaces***
TODO.
### 5.1 Interface Architecture
TODO.
### 5.2 Interface Detailed Design
TODO.

## ***6. System Integrity Controls***
TODO.

## ***Appendix A: TODO***
TODO.