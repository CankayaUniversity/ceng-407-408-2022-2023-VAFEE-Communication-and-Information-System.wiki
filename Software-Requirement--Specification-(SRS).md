# VAFEE Communication and Information Systems (SRS)
## 1. Introduction
 ### 1.1 Purpose
 The purpose of this document is to provide a detailed description of the communication and information 
platform that enables visual, audio and written communication within the institution we call the VAFEE 
Communication and Information System. It will explain the purpose and features of the system, the 
interfaces of the system, what the system will do and under what constraints it should operate. This 
document is intended as a reference for teammates who are developing the project and to be used as a 
reference for the Supervisor following the project.
### 1.2 Scope
VAFEE CIS aims to communicate collectively within the organization or within communities. The starting 
point of this aim is to maximize internal communication due to the development of remote working culture 
and high cost-efficiency after the covid pandemic. Our project does this briefly; will try to maximize video 
chat, audio chat, video and audio meetings, messaging, e-mailing, file sharing, creating groups, creating 
purpose-oriented pages in these groups and preparing a user-specific calendar. Thanks to our application 
that will work as a cross-platform, users will be informed instantly from their fixed and mobile devices. 
Existing systems that provide similar functionality include Skype, Microsoft Teams, Discord, Slack, Zoom. 
Unlike the aforementioned systems, VAFEE CIS provides flexibility for institutions to use their preferred 
database. In this way, the security of their data for institutions and communities is in their own hands.

More specifically, for example, a student on a school operating system is assured of following their lessons 
throughout that system. While the student can attend the student's lectures with video or meeting audio, 
the student will be able to access the points the student missed at the end of the meeting in written form 
from the meeting minutes. In these meetings, screen broadcasting will be made possible and the 
assignment of the Instructor will be transferred to the student instantly. In addition, the student will be 
able to message with other friends via messaging, create groups among themselves, and arrange meetings. 
They will be able to communicate with the instructors by sending an e-mail. They will be able to create 
pages within the group they have created and transfer files on these pages. In addition to the automatic 
compilation of the exam dates created by the instructors in the relevant course programs, the student will 
be able to create the empty places in his own calendar as he wishes.
We conclude the Scope section with the example given above.

### 1.3 Glossary
![image](https://user-images.githubusercontent.com/88800563/209078612-9636ac96-3c46-42ac-9de9-1a82bec8aaa8.png)
### 1.4 References
1. [Cambridge](https://dictionary.cambridge.org/) 
2. [WebRTC](https://webrtc.org/)
### 1.5 Overview of the Document
The second part of the document describes the functions and development methodology of VAFEE Communication and Information Systems.

In the "Requirement Specification" section, "External Interface Requirements", "Functional Requirements", "Performance Requirements", "Software System Attributes" and "Safety Requirements" are explained in detail.

Both sections describe the functionalities of the same product. However, it is described differently because they are intended for different audiences.

## 2. Overall Description
### 2.1 Product Perspective

VAFEE Communication and Information System is a communication application that aims to provide internal communication in general terms. This communication application aims to connect everyone with various features in a way that does not disrupt the hierarchy within the institution.

VAFEE CIS mainly aims to;
*  Video & Audio Meetings: In the past Covid-19 Pandemic, the place of video and audio meetings in the business and education world has become more important than ever. Thanks to this feature, which is one of our main purposes in our application, users will be able to organize audio and video meetings or chats from the application. They will regain the places they missed thanks to the meeting minutes. Thanks to Screen Sharing, meeting participants will be able to instantly transfer the information on their screen-by-screen sharing.

* Messaging & Mailing: With real-time messaging, which is an indispensable part of communication applications in our application, users will be able to reach each other instantly and send e-mails. In addition, while it can communicate with the hierarchically top user via e-mail, it will be able to 
message if the top user allows it.

* Creating Groups: Users will be able to create groups among themselves and other users. A notification will be sent to other users who want to be included in the group, and if this notification is approved, the user to be included in the group will join the group.

* Pages: Users will be able to create pages for their intended use. These pages can be a lecture page, a topic talk page, a file sharing page, and so on. Thanks to these pages, users will be able to access information categorically and share various things. (For example, file sharing, meeting link, etc.)

* Cross-platform operation: The application is designed to run on Windows, Android, iOS and webbased browsers. In this way, users will be able to access the application from anywhere. Thanks to the Android and iOS applications, you will be able to receive instant notifications, thus providing 
uninterrupted communication.

by doing them.

## 2.1.1 Development Methodology
We planned to use Scrum, an agile software development methodology, to develop the project. Scrum is incremental and iterative. In Scrum, the main work is divided into sprints that must be completed within a certain time, which can be an average of 2 weeks. Since Scrum is an agile development methodology, the iteration length of each sprint should be equal. Each Sprint contains missions with their own story points and risk points. The development team should hold a daily meeting, which should be no more than 15 minutes each morning. Scrum has three main roles: product owner, scrum master, and development team. The product owner is the person who provides the requirements, the scrum master is the person who manages the development team. The development team is the group of developers working on the project on schedule. Scrum has some advantages. The first advantage is that it is easier to deal with changes due to short sprints and constant feedback. Another advantage is that problems can be solved quickly thanks 
to morning meetings. It also makes it possible to create quality products at the scheduled time. Sprint is one of the most important features of Scrum methodology. At the end of each sprint, a portion of the project is completed and submitted to the client for verification. Considering these facts, Scrum is the most appropriate methodology for the project. 

## 3. REQUIREMENTS SPECIFICATION
### 3.1 External Interface Requirements
### 3.1.1. User interfaces
The user interface will be worked on Windows and Android.
### 3.1.2. Hardware interfaces
The application requires mobil phone or windows computer. In addition, internal or peripheral camera and microphone are required for image and audio transmission.
### 3.1.3. Software interfaces
There are no software interface requirements for now. May change in the future.
### 3.1.4. Communications interfaces
There are no communication interface requirements for now. May change in the future.
## 3.2 Functional Requirements
### 3.2.1 Creating Video Conference Rooms Use Case
##### Diagram
![image](https://user-images.githubusercontent.com/88800563/209080792-c5c62871-1874-4816-897f-b427892b1633.png)
#### Brief Description
Creating conference rooms feature in a video conferencing application is a feature where users can create their own conference rooms and invite anyone they want to those rooms. With this feature, users can easily create conference rooms necessary for their work or education. For example, a teacher can create a conference room and invite other students in their class so that they can hold a lecture in their classroom using the conference method. In this way, the feature of creating conference rooms makes the video conferencing application useful and practical.
#### Initial Step by Step Description:
1. Initial Step by Step Description:
2. The app displays a list of available conference rooms.
3. The user selects the desired conference room and clicks on the "Join" button.
4. The app prompts the user to enable their camera and microphone.
5. Once the user has enabled their camera and microphone, the app connects them to the conference room.
6. The user can now see and hear other participants in the conference room and participate in the meeting.
7. The user can use the app's chat feature to communicate with other participants in the conference room.
8. The user can use the app's screen sharing feature to share their screen with other participants in the conference room.
9. When the user is ready to leave the conference, they can click on the "Leave" button to end the call and exit the conference room.
### 3.2.2 Share Files Use Case
#### Diagram
![image](https://user-images.githubusercontent.com/88800563/209081653-535f0295-3a3a-4157-9723-142930bd3d15.png)
#### Brief Description
Share Files function is the ability of users of the video conferencing application to share files with each other during a video call. This could include documents, images, and other types of files (this may change in the development). The application should provide a way for users to easily select and share files with other participants in the call. This could be done through a file sharing interface within the application, or by 
allowing users to drag and drop files into the call window. The shared files should be visible to all participants in the call, and each participant should be able to download a copy of any shared files for their own use. This functionality can enhance collaboration and communication during video calls, allowing users to easily share relevant information and materials.
#### Initial Step by Step Description:
1. The user opens the video conferencing app and logs in with their university credentials.
2. The user joins the desired conference room.
3. The user clicks on the "Files" tab in the app's interface.
4. The user can then click on the "Upload" button to select a file from their device to share with other participants in the conference room.
5. Once the file has been uploaded, the app will display it in the "Files" tab for all participants to access.
6. Other participants in the conference room can then download the shared file to their own devices if they wish.
7. The user can also download files that have been shared by other participants in the conference room.
8. The user can leave the conference room at any time by clicking on the "Leave" button in the app's interface.

### 3.2.3 Mail messaging Use Case
#### Diagram
![image](https://user-images.githubusercontent.com/88800563/209082126-c780f78e-8e3f-48a0-a31b-bafebe2fa47a.png)
#### Brief Description
Mail messaging functional requirement refers to the ability of users of the video conferencing application to send and receive messages using a mail system. This could include the ability to compose and send messages to other users of the application, as well as the ability to view and reply to messages received from other users. The mail messaging functionality could be integrated into the video conferencing application, or it could be provided through an external mail system that is accessed through the application (3rd party providers). This functionality can enhance communication and collaboration within the university community, allowing users to easily send and receive messages related to the video conferencing application and other topics.
#### Initial Step by Step Description:
1. User opens the video conferencing app and logs in with their university credentials.
2. User clicks on the "Mail" tab in the app's interface.
3. User can then compose a new message by entering the recipient's email address, a subject line, and the body of the message.
4. User can attach files to the message by clicking on the "Attach" button and selecting the desired files from their device
5. The user can then click on the "Send" button to send the message to the recipient.
6. The receiver will receive the message in their email inbox, along with any attached files.
7. User can also view and manage their sent and received messages by clicking on the "Inbox" and "Sent" tabs in the app's interface
8. The user can leave the app at any time by clicking on the "Log Out" button in the app's interface.
### 3.2.4 Live Chat Use Case
#### Diagram 
![image](https://user-images.githubusercontent.com/88800563/209083154-0f8c96bb-2d2f-4c9e-ba36-517c7b4690c9.png)
#### Brief Description
Live Chat system allows users of a video conferencing application to communicate with each other in real time using a live chat feature. The live chat feature can be accessed through the video conferencing application's user interface, which may include a dedicated chat window or a chat function within the video conferencing window itself. Live chat feature is designed to enhance communication and collaboration during video conferences, making it easy for users to ask questions, share information, and provide feedback in real time.
#### Initial Step by Step Description:
1. User opens the video conferencing app and logs in with their university credentials.
2. User joins the desired conference room.
3. User clicks on the chat tab in the app's interface.
4. User can then type their message in the text field and click on the send button to send the message to other participants in the conference room.
5. The app will display the user's message in the chat window, along with any messages sent by other participants in the conference room.
6. The user can view and respond to messages in the chat in real time.
7. The user can leave the conference room at any time by clicking on the leave button in the app's interface.
### 3.2.5 Profile Management Use Case
#### Diagram
![image](https://user-images.githubusercontent.com/88800563/209083773-70600717-8e3d-49c1-939d-cce5d9962ce9.png)
#### Brief Description
This feature allows users to create and maintain their personal profiles within the application. This includes the ability to provide information about themselves, such as their name, role, and contact details. Users should be able to access their profile settings from the main menu or by clicking on their own name or profile picture within the application. From the profile settings page, users should be able to view and edit their personal information, as well as upload a profile picture and set their availability status. In addition to personal information, the profile management feature should also allow users to specify their preferences for video conferencing, such as their preferred audio and video settings. This will ensure that users can customize their experience and ensure that their audio and video are optimized for their specific needs and preferences (may change in the future development).
#### Initial Step by Step Description:
1. User opens the video conferencing app and logs in with their university credentials.
2. User clicks on the "Profile" tab in the app's interface.
3. User will display the user's current profile information, including their name, email address, and profile picture.
4. Users can edit their profile information by clicking on the "Edit" button.
5. The User can then update their name, email address, and profile picture as desired.
6. The User can save their changes by clicking on the "Save" button.
7. User can also change their password by clicking on the "Change Password" button and entering their current password and the desired new password.
8. The user can log out of the app at any time by clicking on the "Log Out" button in the app's interface.

### 3.2.6 Appointment Manager Use Case
#### Diagram
![image](https://user-images.githubusercontent.com/88800563/209084132-df1931d6-01d0-4356-97af-5490f713eaff.png)
#### Brief Description
This calendar function allows users of a video conferencing application to view their upcoming meetings and join them as needed. The user can access the list of meetings by navigating to the "Meetings" tab or section of the application. The application will display a list of the user's upcoming meetings, including the date and time, the agenda, and the list of attendees. The user can select a specific meeting to view its details and then choose to join the meeting by clicking on the "Join Meeting" button. The application will launch the video conferencing software and connect the user to the meeting, allowing them to participate in the meeting using the audio and video controls provided by the application. The user can leave the meeting at 
any time by clicking on the "Leave Meeting" button. This use case is designed to make it easy for users to stay connected and participate in meetings from any location.
**** Initial Step by Step Description:
1. The user opens the video conferencing application and logs in.
2. The user navigates to the "Calendar" tab or section of the application.
3. The application displays a list of upcoming meetings that the user is scheduled to attend.
4. The user selects a meeting from the list.
5. The application displays the details of the selected meeting, including the date and time, the agenda, and 
the list of attendees.
6. The user can choose to join the meeting by clicking on the "Join Meeting" button.
7. The application launches the video conferencing software and connects the user to the meeting.
8. The user can participate in the meeting by using the video and audio controls provided by the application.
9. The user can leave the meeting at any time by clicking on the "Leave Meeting" button.
### 3.2.7 Contact Manager Use Case
#### Diagram
![image](https://user-images.githubusercontent.com/88800563/209084468-9aaff27f-c68a-4ed0-a682-0bb73d540ac9.png)
#### Brief Description
The friend list and messaging feature allows users to communicate with their friends who are also using the application. This feature is designed to facilitate real time communication between users, even when they are not actively participating in a video conference. To use the friend list and messaging feature, the user can click on the "Friends" tab of the application. The application will display a list of the user's friends. The 
user can select a specific friend from the list by clicking on their name or profile picture. User also can send a private message to the friends.
#### Initial Step by Step Description:
1. The user opens the video conferencing application and logs in.
2. The user navigates to the "Friends" tab.
3. The application displays a list of the user's friends who are also using the application.
4. The user selects a friend from the list.
5. The application displays the conversation or messaging window for the selected friend.
6. The user types and sends a message to the selected friend.
7. The message is delivered to the selected friend's device and displayed in their conversation window.
8. The selected friend can then reply to the message, and the conversation can continue back and forth 
between the two users.


### 3.2.8 DFD Diagrams
#### Level 0
![image](https://user-images.githubusercontent.com/88800563/209084719-8a9ddc08-4baf-4fe1-8d29-ac9aea519cec.png)
#### Level 1
![image](https://user-images.githubusercontent.com/88800563/209084768-43222ed1-bbc1-405e-a1f0-a7fec52858da.png)
#### Level 2
![image](https://user-images.githubusercontent.com/88800563/209084913-f2c0e8f6-1f3c-474d-85d7-6a66b3cb57ac.png)
## 3.3 Performance Requirements
#### Search feature
The search feature give easy and fast results, and the user should be able to reach the place they want to go quickly. 
#### Calling and Messaging 
* VAFEE network requirements for good quality at video and voice calling:

 For 1:1 video calling:

o	600kbps (up/down) for high quality video

o	1.2 Mbps (up/down) for 720p HD video

o	Receiving 1080p HD video requires 1.8 Mbps (up/down)

o	Sending 1080p HD video requires 1.8 Mbps (up/down)

For group video calling:

o	800kbps/1.0Mbps (up/down) for high quality video

o	For gallery view and/or 720p HD video: 1.5Mbps/1.5Mbps (up/down)

o	Receiving 1080p HD video requires 2.5mbps (up/down)

o	Sending 1080p HD video requires 3.0 Mbps (up/down)

For screen sharing only (no video thumbnail): 50-75kbps

For screen sharing with video thumbnail: 50-150kbps

For audio VoiP: 60-80kbps

For VAFEE Phone: 60-100kbps

#### Response Time
* VAFEE network requirements for good response time at video and calling:

Latency (one way)<50ms

Latency (RTT or Round-trip Time) < 100ms
 
Burst packet loss<10% during any 200ms interval
 
Packet loss<1% during any 15s interval
 
Packet inter-arrival Jitter<30ms during any 15s interval
 
Packet reorder<0.05% out-of-order packets 

#### System dependability
* The system has fault tolerance.
* If the host loses connection due to power or internet service outage, VAFEE will appoint a pre-selected co-leader as the host if there is a pre-selected co-leader, otherwise a random attendee will be appointed.
* Error handling.

#### Hardware Interface
1. Ram: Requires 2gb or more.
2. Graphic hardware: Windows OS: Graphics hardware acceleration requires DirectX 9 or later, with 
WDDM 2.0 or higher for Windows 10 (or WDDM 1.3 or higher for Windows 10 Fall Creators Update)
3. Processor: Requires two-core processor. For higher video/screen share resolution and frame rate, 
a four-core processor or better is recommended.
4. Operating system: Windows 7 SP1, Windows 8.1 or later, Windows 10, Windows 11
5. Devices: Standard laptop camera, microphone, and speakers.
## 3.4 Software System attributes 
### 3.4.1. Portability
* VAFEE application iOS, Android side designing by flutter framework and PostgreSQL.
* VAFEE application Web side designing by .NET Core framework and PostgreSQL.
* VAFEE can be use with Android, iOS and windows machines.
### 3.4.2. Performance
* Page navigation is fluid.
* The loading screen come up when connecting.
* Audio and video transfer is synchronously.
* When one side is disconnected while in a call, the video and audio on the other side put on hold.

### 3.4.3 Usability
* In VAFEE, the usual symbols are used, which are accepted by everyone.
* In order for the features in the application to be easily found and used, a design pattern similar to that of other WebRTC applications are used.
## 3.5 Safety requirements
### 3.5.1 User Login Account Security
Each user must have their own unique username and password. Passwords are accepted according to strong policies. Usernames and passwords are saved in an encrypted form. The database where passwords and usernames are stored protected against attacks.
### 3.5.2 Communication Security
VAFEE protect people's messages, voice, and video calls from third party.

VAFEE protect the IP addresses of the people on the call and protect the information that they do not want to be shared against other sides of connection and third parties.

VAFEE warn people to pay attention to their health in case of long-term use of the application.
### 3.5.3 Admin Login Account Security
Normal user accounts are denied access to the admin panel.
## References
* [Lucidchart Use Case](https://www.lucidchart.com/pages/uml-use-case-diagram).
* [Lucidchart Data Flow Diagram](https://www.lucidchart.com/pages/data-flow-diagram).
* [Hardware requirements for Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/hardware-requirements-for-the-teams-app).

