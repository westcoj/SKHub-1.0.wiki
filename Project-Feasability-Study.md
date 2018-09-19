**Team SounderKin Feasibility Study**

Cody W, Jamie P, Josh K
 
**Overview**


----


Team Sounderkin is aiming to provide an application that can be used to play music from home, anywhere. By using a self-hosted server application and paired client application this functionality can be brought forth. The application does not provide server hosting functionality, and that is left up to the discretion of the user. User’s will be able to experience an ad-free streaming service on their device and have access to their own media.
 
**Languages & API’s**


----


The main portion of this project will be performed in python, with some possible java on the side. All interactions between server, client, and the media player are meant to be in python. However, if a mobile app is decided upon it is likely that java will be used. This decision was made by all parties for both learning experience and the more appropriate API’s that can found in python. Though equivalents exist in java, the ones in python seemed simpler to use at first glance.
 
API’s and libraries that will be used include options for playing sound files, UI, and data communication. We’ve looked at wxPython, tkinter, sockets, HTTP, and others when deciding on which we wanted to use in this project. However, it will take some further testing to decide which are our final picks. The communication between client and server must be efficient and secure, so it’s important we choose the best option when it comes to that.
 
**Code Repository Organization**


----


Github will be hosting the main repository, handling any code updates or changes. The client, server and media portions of the application will all be posted together and maintained together. The UI will be handled separately at first while a modular design of it will allow for easy integration. If a mobile app is started it will either be kept in a separate repository all together or separated within the same repository.
 
**System Structure & Storage**


----


Firstly, as of now there are no plans to use separate storage databases along with the project. While data is being communicated back and forth between server and client, it is up to the user to manage their media directory server side, and the data is only temporary client side. So unless we see extreme loads, a database will not likely enter this project.
 
The structure of this project is very simple and requires few steps between different parts of the application. A user will open their device and be greeted with a UI that is the front end of the client application. The client speaks directly to the server, which can either be managed by the user directly or through the client. The client will use a separate part of the application to handle media interactions such as pausing or playing a song. As mentioned before the protocol for handling data communication has not been fully decided upon but will likely be a standard option. Depending on speed and security needs, it may be efficient to use a higher-level protocol for communication rather than defining something new. A diagram of the system structure is provided below.
 
![](https://i.imgur.com/fwYQchH.png)
 
For the UI, we have an ideal state that we would like to reach. However, before we accomplish that, we want to ensure that functionality is working properly. The minimum viable product that we wish to offer is below. It allows the user to listen to songs, know information about what song is playing, skip songs, and change the volume. 
![](https://imgur.com/818BSmR)
![](https://imgur.com/f7VonIq)

A more advanced design is below. This also incorporates a menu at the top, a tracking bar at the bottom that will allow the user to see how far along the song is, and a side menu. The side menu shows what songs are up next and what songs have already been played. The side menu might be changed later on to incorporate more seamlessly into the design of the application.

![](https://imgur.com/aQiZJYm)

![](https://imgur.com/818BSmR)


**Development**


----


The entirety of this project will be developed locally. Since the server is to be self-hosted, that is how it will be treated during development. Three different phases will be included in both development and testing: local, over a network, and between networks. The first will be testing both client and server on the local host. Next will be using the server and client on different machines, but ones that are on the same network. Finally, the server and client will be on different machines and on different networks. If a mobile app is developed, then an android environment will be used for that.
 
**Non-Trivial Requirements**


----


At the most basic level there are three non-trivial requirements for this project. The client, the server, and data communication and handling.
 
**Client**

The client is the portion of the program the user is meant to interact with to get the desired user experience. It should be capable of sending and receiving information from the server and passing along information to the media portion of the application. The client will also handle temporary storage of downloaded songs, and any functions provided to the media player, such as shuffling songs or building a playlist. This will mostly be handled within arrays and making use of lambda functions to handle the variety of songs. If a tag system is implemented, songs can be given them as variables. The client should also be able to handle changing certain server settings by sending various commands to the server.
 
**Server**

The server is the portion of the application that should be fire and forgot. Once the user has set up the server properly, they should not need to touch it again unless they wish to change some settings or turn it off. The server should be capable of finding and cataloging a user’s music directory. It should also be able to send and receive information from the corresponding client and authenticate any communication that occurs. Unauthorized users shouldn’t be able to access the server or get any information from it. Basic settings for the server will include IP address, port number, and music directory.
 
**Data Communication and Handling**

Data communication between server and client will be an integral part of this project, and a certain level of care should be afforded to it. Most communication will be handled on the byte level, which means it can be managed manually and fields can be specified as needed. As a protocol for this hasn’t been decided on yet, the final solution to this has not been decided on. Handling the data is also important and is the main feature of the application. Once the client has the data it needs and has verified it, it will pass it on to the media player part of the application which will provide audio to the user. Tests have been done with different players, such as the one provided by wxPython and pygame, but a final decision hasn’t been made here either. Once further testing on efficiency has been done, a more permanent solution can be chosen.
 
**Division of Labor**


----


The development will be handled by the three of us and will be split appropriately according to interests and previous skills. While the areas will be split up, it will be likely that there will be a lot of crossover and team efforts to finish certain parts of the application.
 
Cody will be handling the back end of the application, ensuring that the user gets the functionality they expect from it. Data communication and handling will be a big part of this as will the media applications functions. With previous experience with server and client applications and previous projects in python, he should be able to handle this task. Jamie will be handling the more social aspects of the project, including logo design and UI design. She will ensure that the application features are represented in a user friendly and accessible way.

Josh will be bouncing between the two of us, helping with both the front and back end portions of development. With his background in both back-end application development and user experience, he should be able to assist on both ends of the application. He will also look into developing tests and developing proper security to ensure a safe data transfer.
 
**Policies & Test Plans**


----


By using branches in git, any work done as individuals can be brought together hopefully seamlessly. The master branch will represent the final product and branches will be created for various additional functions and fixes. As sprint tasks are finished the branches will be merged into the master. If an issue cannot be solved we will create a new branch, push what we have so far, and then ask group members for help. We will test towards the end of each sprint. If a task is merge to the master branch it should be fully functional. At the beginning of each sprint we will lay out the tasks we need to work on and see who need to collaborate with who to finish a specified task.
 
Testing will be done in three phases at the end of each sprint. There will be manual tests, unit tests, and system tests. Phase one will be testing the application on the localhost. Phase two is testing over a network, introducing possible errors and packet loss. Phase three will be testing between networks and will be the ideal use of the application.
 
**Sprint Plan & Deliverables**


----


**Sprint 1**

Basic client and server programs that can properly transfer data between each other on all three network phases.
 
Media player that handles various commands from the client (play, pause, next, etc.)
 
Basic UI that enables easy access to all media player and client functions.
 
Final decisions on which API’s and protocols will be used.
 
Basic versions of client media functions to be implemented (shuffle, playlist options, server configuration.)
 
**Sprints 2 and 3 are likely to change as time goes on and requirements are met or obstacles occur.**
 
**Sprint 2**

Shore up data communication and implement security options.
 
Generate a more professional looking UI to use with the program.
 
Add on other functions to the client (Tags, etc.)
 
Stream data to player, instead of fully downloading a song and then playing.
 
**Sprint 3**

Rigorous testing to ensure all bugs are taken care of.
 
Final UI fixes and changes.
 
Expand application for any last-minute changes.
