## 1. Introduction
* Section 1 is an introduction to the Software Design Document on "VAFEE CIS" and explains the purpose of this document.
* Section 2  explains System Design as UI and Architecture Design. 
* Section 3 specifies the  Reference that contains the  resources that are utilized in the document.
### 1.1 Purpose
This document aims to shed light on the architectural design created and explain the expected/desired graphics of each interface. This system, which we call VAFEE Communication and Information System, is intended to provide visual, voice and written communication within the institution or between communities. This document is designed to be a reference for teammates developing the project and for reference to the Supervisor who is following the project.
### 1.2 Scope Of The Project
VAFEE CIS aims to communicate  individually or collectively  within the organization or within communities. It is intended to maximize this communication by reinforcing it with the features that will be mentioned later in the document.
In this document, the pages available in our application will be described visually, functionally and architecturally.  
### 1.3 Glossary
![image](https://user-images.githubusercontent.com/88800563/210945637-61e84b3c-097b-41f7-adc6-384bed00ff3a.png)

### 1.4 References
* [1] https://dictionary.cambridge.org/
* [2] https://webrtc.org/
### 1.5 An Overview
#### 1.5.1	Overview of Document
*  Section 1 is  an introduction  to the  Software Design Document on "VAFEE CIS".
* Chapter 2  explains System Design as UI and Architecture Design. 
* Chapter 3  shows a drawing of the Requirement Matrix.
* Section 4 specifies the  Reference  that contains the  resources that are utilized in the document.
#### 1.5.2	Overview of Project
The starting point of this project is to maximize internal communication due to the development of remote working culture and high cost-efficiency after the C ovid-19 pandemic  we have experienced  . Our project briefly describes this; video chat, voice chat, video and audio meetings, messaging, mailing, file sharing, creating groups, creating purpose-built pages in these groups and preparing a user-specific calendar. Thanks to our application that will work as a cross-platform, users will be informed instantly from their fixed and mobile devices.

## 2. System Design
### 2.1 Architectural Design

This section of the SDD describes the overall architecture of the application. The system will be developed using a combination of .NET, Vue JavaScript, HTML, CSS, and Dart (Flutter), with a backend implemented in C# and the libraries from .NET Core such as Entity Framework Core. WebRTC will be used for the video calling functionality, and the mobile version of the app will be developed with Flutter. The system will use PostgreSQL as its database. The overall architecture of the system consists of three main components:

1.  A web-based user interface for accessing the video conferencing and information system from a desktop or laptop computer. This interface will be implemented using Vue JavaScript, HTML, and CSS.

2. A mobile app for accessing the system from a smart phone or tablet. This app will be developed using Flutter.

3. A backend server for storing and processing data, handling authentication, and coordinating communication between the user interface and the mobile app. This server will be implemented using C# and .NET Core, and will use PostgreSQL as its database.


### 2.1.1 Activity Diagram
![image](https://user-images.githubusercontent.com/88800563/210949309-de3ceaee-b8b4-4bfe-9537-d89327332930.png)

### 2.1.2 Sequence Diagrams


1. **Contacts**



![image](https://user-images.githubusercontent.com/88800563/210947212-e58eb9f5-c538-4dc4-b690-3294dadc5bee.png)
***


2. **Live Chat**


![image](https://user-images.githubusercontent.com/88800563/210947432-4cd74f01-89df-4b2d-b86d-42cb80f3b7c2.png)
***


3. **Mail And Messaging**


![image](https://user-images.githubusercontent.com/88800563/210947476-2b2ef0f8-78d8-449f-b693-66d4fb576ad2.png)
***

4. **Profile Management**

![image](https://user-images.githubusercontent.com/88800563/210947507-60009bea-13f7-4417-aee7-1ada50daee26.png)

***

5. **Schedule**


![image](https://user-images.githubusercontent.com/88800563/210947561-3935b26f-3277-435a-8fbe-f3f896a32d73.png)
***
6. **Share Files**


![image](https://user-images.githubusercontent.com/88800563/210947641-4274c4f2-3b8b-4658-8915-1a28633e4d39.png)

***

7. **Video Conferences**


![image](https://user-images.githubusercontent.com/88800563/210947694-dbef8359-5eff-450a-9c41-1df4a0be1bb3.png)

***

### 2.1.3 Class Diagram
![image](https://user-images.githubusercontent.com/88800563/210946568-a20fc0c0-ca40-4cb2-8b99-c1fd0043994a.png)

### 2.2 User Interface Design

* Home Page


![image](https://user-images.githubusercontent.com/88800563/210951345-b4d8cacb-e8f2-41d9-8928-45866d37b317.png)


***


* Meeting Page


![image](https://user-images.githubusercontent.com/88800563/210950455-1c0014d0-2061-4ff0-b893-f7a55b848cac.png)

***

* Video Conferences


![image](https://user-images.githubusercontent.com/88800563/210950202-b6a09df5-3eb2-4ee7-98f7-ceb161ac1c31.png)


***

* Login Page


![image](https://user-images.githubusercontent.com/88800563/210950288-123d9ef7-9b7f-46e0-b789-9d62ffe35140.png)


***

* Profile Page


![image](https://user-images.githubusercontent.com/88800563/210950361-03cd3533-01cf-4b2e-9786-fb2ef1a5a066.png)



***

* Calender Page


![image](https://user-images.githubusercontent.com/88800563/210950558-7f42849c-ced1-408b-9dc5-a0636b184b97.png)



## 3. References
