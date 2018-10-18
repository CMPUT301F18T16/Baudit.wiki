# Software Requirements Specification

**NOTE THIS DOCUMENT IS A WORK IN PROGRESS**

## For Baudit
Version 0.0.0
Prepared by [Nathan Klapstein](https://github.com/nklapste)  
[CMPUT301F18T16](https://github.com/CMPUT301F18T16)  
2018-10-16 

## TODO:
- [x] reference use cases
- [ ] reference user stories
- [ ] provide formal requirements
- [ ] proofread document
- [ ] add proof of concept details
- [ ] resolve and internal TODOs within this document
- [ ] remove any `--edit` notes within this document
- [ ] validate that all components of this document are properly filled
- [ ] validate that this document meets the requirements of Project Part 2
- [ ] validate that this document maintains the IEEE standard of a SRS
- [ ] delete this TODO block when all previous TODOs are complete

## Document Mentions
This document is adapted from [SRS-Template](https://github.com/jam01/SRS-Template) by [jam01](https://github.com/jam01)

Table of Contents
=================
* [Revision History](#revision-history)
* [Introduction](#1-introduction)
  * 1.1 [Document Purpose](#11-document-purpose)
  * 1.2 [Product Scope](#12-product-scope)
  * 1.3 [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
  * 1.4 [References](#14-references)
  * 1.5 [Overview](#15-overview)
* [Overall Description](#2-overall-description)
  * 2.1 [Product Perspective](#21-product-perspective)
  * 2.2 [Product Functions](#22-product-functions)
  * 2.3 [Product Constraints](#23-product-constraints)
  * 2.4 [User Characteristics](#24-user-characteristics)
  * 2.5 [Assumptions and Dependencies](#25-assumptions-and-dependencies)
  * 2.6 [Apportioning of Requirements](#26-apportioning-of-requirements)
* [Requirements](#3-requirements)
  * 3.1 [External Interfaces](#31-external-interfaces)
    * 3.1.1 [User Interfaces](#311-user-interfaces)
    * 3.1.2 [Hardware Interfaces](#312-hardware-interfaces)
    * 3.1.3 [Software Interfaces](#313-software-interfaces)
  * 3.2 [Functional](#32-functional)
  * 3.3 [Quality of Service](#33-quality-of-service)
    * 3.3.1 [Performance](#331-preformance)
    * 3.3.2 [Security](#332-security)
    * 3.3.3 [Reliability](#333-reliability)
    * 3.3.4 [Availability](#334-availability)
  * 3.4 [Compliance](#34-compliance)
  * 3.5 [Design and Implementation](#35-implementation)
    * 3.5.1 [Installation](#351-installation)
    * 3.5.2 [Distribution](#352-distribution)
    * 3.5.3 [Maintainability](#353-maintainability)
    * 3.5.4 [Reusability](#354-reusability)
    * 3.5.5 [Portability](#355-portability)
    * 3.5.6 [Cost](#356-cost)
    * 3.5.7 [Deadline](#357-deadline)
    * 3.5.8 [Proof of Concept](#358-proof-of-concept)
* [Verification](#4-verification)
* [Appendixes](#4-appendixes)

## Revision History
| Name | Date    | Reason For Changes  | Version   |
| ---- | ------- | ------------------- | --------- |
| Nathan Klapstien | 2018-10-16 | Initial reformatting and documentation | 0.0.0 |

<!--
      * 3.1.1.1 [Usability](#-external-interfaces)
      * 3.1.1.2 [Convenience](#-external-interfaces)
      * 3.1.2.1 [Interoperability](#-external-interfaces)
      * 3.1.3.1 [Interoperability](#-external-interfaces) -->

## 1. Introduction
<!-- The introduction of the SRS should provide an overview of the entire SRS -->

### 1.1 Document Purpose
Describe the purpose of the SRS and its intended audience.

### 1.2 Product Scope
Identify the product whose software requirements are specified in this document, including the revision or release number. Explain what the product that is covered by this SRS will do, particularly if this SRS describes only part of the system or a single subsystem. Provide a short description of the software being specified and its purpose, including relevant benefits, objectives, and goals. Relate the software to corporate goals or business strategies. If a separate vision and scope document is available, refer to it rather than duplicating its contents here.

### 1.3 Definitions, Acronyms and Abbreviations

-- edit Nathan
#### TODO: 
* maybe we should consolidate our glossary

The global glossary for the software can be found at:
https://github.com/CMPUT301F18T16/Baudit/wiki/Glossary

### 1.4 References
List any other documents or Web addresses to which this SRS refers. These may include user interface style guides, contracts, standards, system requirements specifications, use case documents, or a vision and scope document. Provide enough information so that the reader could access a copy of each reference, including title, author, version number, date, and source or location.

-- edit Nathan

Internal requirement documents for the software:
* [Wiki Home](https://github.com/CMPUT301F18T16/Baudit/wiki)
* [User Stories](https://github.com/CMPUT301F18T16/Baudit/wiki/User-Stories)
* [Use Cases](https://github.com/CMPUT301F18T16/Baudit/wiki/Use-Cases)
* [Release Planning](https://github.com/CMPUT301F18T16/Baudit/wiki/Release-Planning)

Global references page for the software:
https://github.com/CMPUT301F18T16/Baudit/wiki/Information-Sources

### 1.5 Overview
Describe what the rest of SRS contains and how it is organized.

This document describes the software requirements specification (SRS) of the software "Baudit". Any further mentions to "the software" directly translates to the Android application Baudit. All references/mentions of "the software" henceforth may be directly swapped with Baudit.

This SRS document is adapted from a [SRS-Template](https://github.com/jam01/SRS-Template) by [jam01](https://github.com/jam01).

## 2. Overall Description
<!-- This section of the SRS should describe the general factors that affect the product and its requirements. This section does not state specific requirements. Instead, it provides a background for those requirements, which are defined in detail in Section 3 of the SRS, and makes them easier to understand. -->

### 2.1 Product Perspective
Describe the context and origin of the product being specified in this SRS. For example, state whether this product is a follow-on member of a product family, a replacement for certain existing systems, or a new, self-contained product. If the SRS defines a component of a larger system, relate the requirements of the larger system to the functionality of this software and identify interfaces between the two. A simple diagram that shows the major components of the overall system, subsystem interconnections, and external interfaces can be helpful.

### 2.2 Product Functions
Summarize the major functions the product must perform or must let the user perform. Details will be provided in Section 3, so only a high level summary (such as a bullet list) is needed here. Organize the functions to make them understandable to any reader of the SRS. A picture of the major groups of related requirements and how they relate, such as a top level data flow diagram or object class diagram, is often effective.

### 2.3 Product Constraints
This subsection of the SRS should provide a general description of any other items that will limit the developer’s options. These include:  
a) Interfaces to users, other applications or hardware.  
b) Quality of service constraints.  
c) Standards compliance.  
d) Constraints around design or implementation.

### 2.4 User Characteristics
Identify the various user classes that you anticipate will use this product. User classes may be differentiated based on frequency of use, subset of product functions used, technical expertise, security or privilege levels, educational level, or experience. Describe the pertinent characteristics of each user class. Certain requirements may pertain only to certain user classes. Distinguish the most important user classes for this product from those who are less important to satisfy.

-- edit Nathan
#### TODO: 
* define users (patient, Care Provider)

### 2.5 Assumptions and Dependencies
List any assumed factors (as opposed to known facts) that could affect the requirements stated in the SRS. These could include third-party or commercial components that you plan to use, issues around the development or operating environment, or constraints. The project could be affected if these assumptions are incorrect, are not shared, or change. Also identify any dependencies the project has on external factors, such as software components that you intend to reuse from another project, unless they are already documented elsewhere (for example, in the vision and scope document or the project plan).

### 2.6 Apportioning of Requirements
Apportion the software requirements to software elements. For requirements that will require implementation over multiple software elements, or when allocation to a software element is initially undefined, this should be so stated. A cross reference table by function and software element should be used to summarize the apportionments.

Identify requirements that may be delayed until future versions of the system (e.g., blocks and/or increments).

## 3. Requirements
<!-- Specify all of the software requirements to a level of detail sufficient to enable designers to design a software system to satisfy those requirements. Specify all of the software requirements to a level of detail sufficient to enable testers to test that the software system satisfies those requirements. At a minimum, describe every input (stimulus) into the software system, every output (response) from the software system, and all functions performed by the software system in response to an input or in support of an output.

The specific requirements should:
a) Be stated in conformance with all the characteristics described in subclause 5.2 of ISO/IEC/IEEE 29148:2011.
b) Be cross-referenced to earlier documents that relate.
c) Be uniquely identifiable.  -->

### 3.1 External Interfaces
<!-- Define all in puts into and outputs from the software system. Each interface defined should include the following content:
a) Name of item;
b) Description of purpose;
c) Source of input or destination of output;
d) Valid range, accuracy, and/or tolerance;
e) Units of measure;
f) Timing;
g) Relationships to other inputs/outputs;
h) Screen formats/organization;
i) Window formats/organization;
j) Data formats;
k) Command formats;
l) Endmessages. -->

#### 3.1.1 User interfaces
Describe the logical characteristics of each interface between the software product and the users. This may include sample screen images, any GUI standards or product family style guides that are to be followed, screen layout constraints, standard buttons and functions (e.g., help) that will appear on every screen, keyboard shortcuts, error message display standards, and so on. Define the software components for which a user interface is needed. Details of the user interface design should be documented in a separate user interface specification.

The software shall conform to the UI standards provided by [Material Design](https://material.io/design/).

The software shall conform to the UI standards provided by [Android](https://developer.android.com/guide/topics/ui/).

#### 3.1.1 Hardware interfaces
Describe the logical and physical characteristics of each interface between the software product and the hardware components of the system. This may include the supported device types, the nature of the data and control interactions between the software and the hardware, and communication protocols to be used.

--edit Nathan

The software shall conform to Android's default hardware level interfaces where necessary.

#### 3.1.1 Software interfaces
Describe the connections between this product and other specific software components (name and version), including databases, operating systems, tools, libraries, and integrated commercial components. Identify the data items or messages coming into the system and going out and describe the purpose of each. Describe the services needed and the nature of communications. Refer to documents that describe detailed application programming interface protocols. Identify data that will be shared across software components. If the data sharing mechanism must be implemented in a specific way (for example, use of a global data area in a multitasking operating system), specify this as an implementation constraint.

--edit Nathan

The software shall conform to Android's default software level interfaces where necessary.

The software shall conform to Elasticsearch's default software level interfaces where necessary.

### 3.2 Functional

### 3.3 Quality of Service
<!-- Quality requirements state additional, quality-related properties that the functional effects of the  software should have. -->

#### 3.3.1 Performance
If there are performance requirements for the product under various circumstances, state them here and explain their rationale, to help the developers understand the intent and make suitable design choices. Specify the timing relationships for real time systems. Make such requirements as specific as possible. You may need to state performance requirements for individual functional requirements or features.

--edit Nathan

The software shall meet its usage requirement(s) in a timely matter that is acceptable for the end user.

The software shall meet its performance requirement(s) whilst consuming a level of system resources that is acceptable to the end user.

#### 3.3.2 Security
Specify any requirements regarding security or privacy issues surrounding use of the product or protection of the data used or created by the product. Define any user identity authentication requirements. Refer to any external policies or regulations containing security issues that affect the product. Define any security or privacy certifications that must be satisfied.

--edit Nathan

The software shall adopt a standpoint of security that prioritizes the confidentiality and anonymity of the end user.

The software shall adopt the usage of encryption in transfer protocols such as SSL and HTTPS where possible.

The software shall follow Android security best practices.

The software requires that all users provide a valid login on startup.

#### 3.3.3 Reliability
Specify the factors required to establish the required reliability of the software system at time of delivery.

--edit Nathan

The software shall be reliable in an Android application context. Users under a reasonable usage session shall not face any interruptions of service and/or loss of data.

The software shall follow Android reliability best practices.

#### 3.3.4 Availability
Specify the factors required to guarantee a defined availability level for the entire system such as checkpoint, recovery, and restart.

### 3.4 Compliance
Specify the requirements derived from existing standards or regulations, including:  
a) Report format;  
b) Data naming;  
c) Accounting procedures;  
d) Audit tracing.  

For example, this could specify the requirement for software to trace processing activity. Such traces are needed for some applications to meet minimum regulatory or financial standards. An audit trace requirement may, for example, state that all changes to a payroll database shall be recorded in a trace file with before and after values.

### 3.5 Design and Implementation

#### 3.5.1 Installation
Constraints to ensure that the software-to-be will run smoothly on the target implementation platform.

--edit Nathan

Installation of the software shall follow normal practices for Android development.
 
The practices noted in https://developer.android.com/studio/publish/preparing shall be followed where possible to ensure compatibility with the majority of android devices and the Google Play App Store.

#### 3.5.2 Distribution
Constraints on software components to fit the geographically distributed structure of the host organization, the distribution of data to be processed, or the distribution of devices to be controlled.

-- edit Nathan

Distribution of the software will consist of a debug APK containing the most updated version of the software.

Git tags may be used to "sign-off" releases to a specific version identifier. Such releases should be guaranteed of meeting requirements complying to both internal (as noted within this SRS) and external standards for Android applications. 

Git tag releases of the software shall be hosted publicly on Github at the following location: https://github.com/CMPUT301F18T16/Baudit/releases

#### 3.5.3 Maintainability
Specify attributes of software that relate to the ease of maintenance of the software itself. These may include requirements for certain modularity, interfaces, or complexity limitation. Requirements should not be placed here just because they are thought to be good design practices.

--edit Nathan
##### TODO:
* note the usage of OO to increase Maintainability

The software shall adopt best practices to ensure that the source code is in a easily maintainable state.

The software shall provide effective development documentation in the form of external documentation (GitHub Wiki hosted documentation) and internal documentation (Source code comments and JavaDocs).

The software's source code shall incorporate elements of Object-Orientation (OO) to ensure ease of maintenance.

#### 3.5.4 Reusability
Due to the software being an open-source app under a MIT license shall be open for re-use in both legal terms and development terms. Source code for the software shall be free to investigate and extend upon for personal/commercial usage.

Efforts should be made within the development of the software to ensure source code is easy to extend upon for both internal and external teams.

The software's source code shall incorporate elements of Object-Orientation (OO) to ensure ease of reuse.

Also see the software's [Reuse Statement](https://github.com/CMPUT301F18T16/Baudit/wiki/Reuse-Statement) page.

#### 3.5.5 Portability
Specify attributes of software that relate to the ease of porting the software to other host machines and/or operating systems.

-- edit Nathan

The software should be portable for the present (2018-10-16) range of Android devices running from API version 15 to present API version 28. 

Efforts should be made to "future-proof" the software for future versions of Android.

#### 3.5.6 Cost

-- edit Nathan

The software being an open-source app under a MIT license shall be of no cost for both end users and developers.

Any costs occurred by the developers, contributors and/or users within the development and/or usage of the software will be considered personal expenses. CMPUT301F18T16 will hold no liability to expenses occurring to either the developers of the software, contributors, and/or users of the software.

#### 3.5.7 Deadline

-- edit Nathan

The software has hard deadline of 2018-12-03 for a working prototype.

#### 3.5.8 Proof of Concept

## 4. Verification
Provide the verification approaches and methods planned to qualify the software. The information items for verification are recommended to be given in a parallel manner with the information items in Section 3.

-- edit Nathan
### TODO: 
* maybe note instructor validation / peer code review / unit and integration testing efforts

## 5. Appendixes
