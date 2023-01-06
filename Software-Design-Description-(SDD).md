## 1. Introduction
* [Section 1 is  an introduction  to the  Software Design Document on "VAFEE CIS".]
* Chapter 2  explains System Design as UI and Architecture Design. 
* Chapter 3  shows a drawing of the Requirement Matrix.
* Section 4 specifies the  Reference  that contains the  resources that are utilized in the document.
## References
* [Lucidchart Use Case](https://www.lucidchart.com/pages/uml-use-case-diagram).
* [Lucidchart Data Flow Diagram](https://www.lucidchart.com/pages/data-flow-diagram).
* [Hardware requirements for Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/hardware-requirements-for-the-teams-app).
### 1.1 Purpose
This document aims to shed light on the architectural design created and explain the expected/desired graphics of each interface. This system, which we call VAFEE Communication and Information System, is intended to provide visual, voice and written communication within the institution or between communities. This document is designed to be a reference for teammates developing the project and for reference to the Supervisor who is following the project.
### 1.2 Scope Of The Project
VAFEE CIS aims to communicate  individually or collectively  within the organization or within communities. It is intended to maximize this communication by reinforcing it with the features that will be mentioned later in the document.
In this document, the pages available in our application will be described visually, functionally and architecturally.  
### 1.3 Glossary
### 1.4 Overview
The starting point of this project is to maximize internal communication due to the development of remote working culture and high cost-efficiency after the Covid-19 pandemic  we have experienced. Our project briefly describes this; video chat, voice chat, video and audio meetings, messaging, mailing, file sharing, creating groups, creating purpose-built pages in these groups and preparing a user-specific calendar. Thanks to our application that will work as a cross-platform, users will be informed instantly from their fixed and mobile devices.
### 1.5 Motivation
## 2. System Design
### 2.1 Architectural Design

This section of the SDD describes the overall architecture of the application. The system will be developed using a combination of .NET, Vue JavaScript, HTML, CSS, and Dart (Flutter), with a backend implemented in C# and the libraries from .NET Core such as Entity Framework Core. WebRTC will be used for the video calling functionality, and the mobile version of the app will be developed with Flutter. The system will use PostgreSQL as its database. The overall architecture of the system consists of three main components:

1) A web-based user interface for accessing the video conferencing and information system from a desktop or laptop computer. This interface will be implemented using Vue JavaScript, HTML, and CSS.

2) A mobile app for accessing the system from a smart phone or tablet. This app will be developed using Flutter.

3) A backend server for storing and processing data, handling authentication, and coordinating communication between the user interface and the mobile app. This server will be implemented using C# and .NET Core, and will use PostgreSQL as its database.


#### 2.1.1 Activity Diagram
#### 2.1.2 Sequence Diagrams
#### 2.1.3 Class Diagram
### 2.2 User Interface Design
## 3. References
