# SounderKin Final Report

Prepared by: Cody West, Josh Krolik

# Abstract

In today’s world all kinds of media are being streamed around the world at all times. Streaming services such as Netflix, Spotify, Pandora, Hulu, and many others have all performed well in the current market, as on demand entertainment becomes the norm. Some have established monthly subscription models to avoid advertisements, while others use a mix of subscriptions and advertisements to meet economic demands. Spotify has a subscription that a user can sign up for, but even here there are suggested playlists and artists, otherwise known as advertisements, for the user to look at. On the other hand, there are self service streaming applications that exist if someone wants to set up their own server. Plex, Icecast, and others are in this market, each with their own flaws and strengths. Plex is intuitive and easier to use, but the UI for audio streaming is lacking. Icecast and its many fellows all work in an ideal manner, but can quickly become confusing, especially when something goes wrong. For this capstone, the idea is to bring together a streaming app that can be self hosted in order to avoid advertisements, and yet be simple enough for the average determined user to set up.

The SounderKin application is an example of an application that could meet these demands. It’s purpose is to stream audio media from a self hosted server to a variety of platforms. An audio library determined by the user is linked with the server, which can then be streamed to desktop or mobile phone, using a directory file to keep track of file locations. A web application also exists for SounderKin, but runs on its own framework, seperate from the main application. With a variety of options, a user could ideally have their music library at their fingertips, as long as they have a connection.

# Introduction

When a user wishes to gain access to their music library through SounderKin, they have several options from where to start. Regardless of platform they can choose to use the webapp, and load the proper address. Or a user can choose to load the mobile application on their phone, accessing the SounderKin server wherever they’ve placed it. Finally they can use the desktop app to access that same server. If using the web application, the user merely has to use a script to build a directory array, and place that array in the web application code. Inside the web application code, the song array is placed into the initialization of AmplitudeJS, a module for javascript that can handle many audio features including playlists and shuffling. The javascript takes note of the list in case the user creates a playlist, it tracks current songs and upcoming ones, as well as setting up the playlist creation tab. From here the user can easily access any music that’s held by the web application.

For the desktop and mobile applications (assuming the user is using the SounderKin server), the user will first have to set the server up. When the server code is ran, it will attempt to find its configuration file, and upon failing will ask the user questions on how they want the server set up, including where it should look for music files. Once configuration is set, the server starts up, keeping a console open for interactivity though it’s not needed. With the server running the user can start up either the desktop or mobile application which will also try and find a configuration file. On failing to find this file, a setup script will run allowing the user to set up their connection properly. Once the connection is verified, the user can grab the directory file, and start streaming music to their device, as well as create playlists and batch download files. A simple overview of the SounderKin system can be seen below (Figure 1).

![](https://i.imgur.com/Vg2dEFM.png)

# SounderKin Streaming Service

### SounderKin Server

**Past Implementation**

The SounderKin server, as well as the client back end have probably seen the most changes over the course of the project. In the first version of the project, the server and client connected via a custom TCP exchange, moving data in ways they expected and knew how to understand. This was a cumbersome and not entirely reliable way of transmitting data, but it did avoid importing other modules to handle the process. In time during a staged ‘client meeting”, it was suggested to use common protocols over custom ones. So during sprint three, the entirety of the server and client were reworked to use HTTP, using common GET and HEAD requests. For this reason the server is much more fluid, and many features became easier to implement, without losing anything vital to the project.  This also made it possible for the client application to work with already established standard HTTP servers.

**Current Implementation**

As mentioned earlier, the server is now based around HTTP, using custom methods to handle any requests that come from the server. The server is entirely written in python, and uses its HTTPRequestHandler modules as a base for its own custom handler. When the server receives a get request from the client that matches an audio file or directory file, the server responds appropriately, but ignores all other requests. It also responds to HEAD requests in order to verify that files exist. Both PUT and POST options were considered, but without a way to validate secure users, they were deemed a hazard if implemented. The server also takes care of building the directory file for the user, using the location the user specified when running the server for the first time. It sorts through the directory its fed, finding any matching audio files and processing their tags as it goes. In order to process tags, the server uses the Mutagen API, which can read mp3 and other audio files and correctly obtain their metadata such as title and artist. Once a files metadata is gathered, its placed inside a SKFile object, which will be discussed later. The SKFile holds the relevant metadata and location of the file, and all of these SKFiles are placed into an array. Once the entire fed directory has been walked, the server builds its directory file using the data gathered in the SKFiles array. This directory file can tell the client applications what songs are available, their metadata, and where to request them from. Once this file is done, the server is ready to serve requests. This version of the server meets the goal of being ‘fire-and-forget’ but lacks and security or authentication. During a ‘client meeting’ it was decided that security lay beyond the scope of this project, and so was put aside for other features.

### SounderKin Desktop Application

**Past Implementation**

As stated in the server section, the client back-end got a rather hefty overhaul when switching from TCP to HTTP. The switch has greatly benefitted the back-end, cleaning up lots of unnecessary code and speeding up the process. Beforehand the client was used to do a lot of the decision making when it came to what messages to send to the TCP server. Now the client merely builds the requests given to it by the GUI. 

**wxPython**

Building the UI was one of the major tasks in sprint one, and continued on until the end of this project. The decision of GUI kits was between tKinter and wxPython. In the end wxPython had a better media player widget, which is the main feature of the application, and so was decided upon. The mediactrl widget is the centerpiece of the application, able to load proper URI’s fed to it, handle typical media commands, and report current attributes of the loaded media. By making use of different widgets, we managed to create a media player that can handle typical commands such as play, pause, and skips as well as more advanced ones such as shuffle, playlist options, and batch downloading. The image below (Figure 2) show the main page of the application. On the right side is the currently loaded list which the player is going through, and on the left are all the player controls.

![](https://i.imgur.com/mbXt1pw.png)

_Figure 2: Desktop App Main Screen_

**Requests**

While the mediactrl provided by wxPython handles URI’s by itself, this only works for media files. In order to properly set up the library for the client, it needed a way to retrieve the directory file from the server. Building HTTP commands can be cumbersome and take up lots of space if done individually. However with the Requests API building HTTP messages becomes incredibly easy. Using this API allows for error checking in case the file no longer exists, and makes getting the directory file much simpler. While the API isn’t used for anything else, if other features such as tag editing were implemented in the application, it would aid in the development of them as well.

**Current Implementation**

The latest version of the desktop application boasts a number of features that weren’t included before. A settings page allows for total control of the current session, making it easier to change on the fly. The application now includes hotkey, both for menu options and player controls. The file menu has been cleaned up with options that are more intuitive. The client now allows for specific time skips via clicking on the time bar, and the app keeps track of the current time and the max time of the current track. By using the hide list button, a user can keep the window up, but in a much more minimized view. This all put together makes for a functional music player application. In the image below, the minimized view is displayed along with some of the options and their respective hotkeys (Figure 3).

![](https://i.imgur.com/VyEHNiX.png)

_Figure 3: Desktop Application Mini Screen with Hotkeys_

### SounderKin Files

**SKMedia**

SKMedia is the part of the application that keeps track of the playlists used in the desktop application. It takes in the default list provided by the server directory file, and also tracks the playlists created by the user. This is all accomplished with the SQLite API for python. Since there aren’t any complicated or numerous database operations going on, a more robust database option isn’t needed. SQLite more than provides the speed and operations necessary for a database of the expected size Unique artists and albums are gathered from the default list when the user is creating a playlist or downloading files. SKMedia also handles shuffling whichever playlist is currently loaded in the player.

**SKFile**

Briefly mentioned before, SKFile holds all the relevant information about a single music file. It holds the title, path to the file, artist, album, duration, and a unique index. By using the unique indexes attributed to SKFiles, the client application can quickly move through songs, requesting the SKFile’s internal information via index. Both the client and server use SKFile, meaning they have a common data format between them.

### SounderKin Web Application

**HTML/Javascript**

In sprint three, during a ‘client meeting’ it was suggested that the application move to different platforms such as IOS or Web. After some initial research, it was decided that a web app would be easier to design since there was a limitation on the devices we had. To build the web app, a variety of different options were looked into, such as Node, React, and Native, but the simplest option also seemed to be the best. With just some HTML, CSS, and plain Javascript it was possible to create a web app that functioned similarly to the main application. A week was spent researching these different options, and then a second week was spent developing the web application. The results, while perhaps not visually appealing, function at a satisfactory level. The web app offers basic playing functions, playlist options, shuffle, and more in depth track display. The only issue here is that different browsers treat the styling different, which can cause some odd behaviors in certain browsers. A detailed image is shown below along with highlighted areas (Figure 4).

The area labelled upcoming songs displays the next 5 songs that are in the playlist. If the shuffle function is on (the shuffle icon turns red) then these will display the next five songs that are normally after the current song, rather than the song next in the shuffle list. The playlist creation section is how a user can set a playlist of their choosing. The first drop down menu allows choices between artist, album, and default. Once one of these options are chosen, the user can pick a corresponding artist or album to load as the playlist. The final section is the time bar for the song. The grey part of the bar is the part of the song that hasn’t buffered yet, while the black coloring means that much of the song has been loaded and is ready for play. The In Play section is just an indicator of what the current song is, showing both title and artist.

![](https://i.imgur.com/Ht5MuUS.png)

_Figure 4: Labelled Web App Screen_

**AmplitudeJS**

Most of the functionality included in the web application comes from the AmplitudeJS module. It creates an easy way to manage an array of songs represented by json objects. It can handle a global playlist that reacts to the global commands such as shuffle that can be assigned to html elements. For example the play function is bound to the play button in the web application. Amplitude also makes it easy to keep track of the percentage of the song that's been played, as well as the percentage that’s been loaded. Creating playlists takes in the user input and selects the songs in the array that match the parameters. Then Amplitude is initialized with that new array of songs which updates the web application with the new list.

### SounderKin Android Application

**Past Implementation**

Just like with the desktop application, the Android application originally used the TCP to handle the sending and receiving files between the client and the server. The result was the app ran a lot slower, taking up to 10 seconds to play a begin playing a song as the application had to fully download it  before playing.On top of this, occasionally the application would not correctly receive and store the file creating more headaches with the implementation.. The switch to HTTP greatly improved the speed the app, allowing it to stream each song so the application would no longer pause while waiting for the download to complete. It also eliminated any errors we were getting likely related to getting the size of each song before downloading in the TCP implementation.

**HTTPURLConnection**

To create HTTP requests, the Java library HttpURLConnection was used. Similar to Python requests, it greatly simplified creating the requests and getting the response from the server. Using Android’s built in media player which allowed streaming URI’s, all that was necessary was a simple request to the server to to get the server library and another to get each song. This gave us an easy way to get response codes from the server to handle any errors that may occur in the process.

**Fragment**

The Android Fragment API was used for the structure of the UI. Using fragments allowed us to create separate pages for the connection settings, music player, and the song library with tab layouts as seen on the bottom of Figure 5. This was chosen because we would be able to have all parts of the application on a single activity. In addition, it made passing data from one fragment to another, a very simple task by having all shared data pass through the main activity. The home fragment containing the main page. Here the user can view their library, select and create playlists, and shuffle their lists, select songs to play. Selected songs would send information to the main activity and switch to the music player fragment, where the sent data would then be gathered to play the song.

![](https://i.imgur.com/n1db2Nt.png)

_Figure 5: Android App Main Screen_

#  Github Repository and Management 

We had a master branch which we all pushed to once our changes were ready. Besides that, we created separate branches that we would use to work on our tasks. Sprint records were maintained in ZenHub. We would create tasks for ourselves at the beginning of each sprint and then mark them as done as the weeks went on. Cody acted as our product owner and directed the flow of work and what we prioritized. 

# Technical Growth

**Cody**

While I had some experience working with servers and data communication, I had no prior experience with web development before this project. Having to research different methods of web development and mess around with them all within a week really spurred me on to learn as much as I could. While I wouldn’t say I’m highly experienced now, I can say that I’m much more adept then I was. I feel capable of building basic web applications, and with more time I think I could gain valuable skills in that area. I built the SounderKin web application from scratch, and even though I used some incredibly helpful APIs, I still feel accomplished in managing to create the application in such a short amount of time.

Over the many different reports and management requirements for this project, I feel as though I’ve learned quite a bit about managing a larger project. Though I still find creating issues and making sure to not every detail a pain, I can see why it is so useful when it comes to these projects. I’m not sure I’ll use that knowledge on personal small scale projects, but I can definitely see myself using it out in the field or on larger scale projects.

Finally I can certainly say I have learned another GUI toolkit. Perhaps not mastered, but I’m definitely adept with it. Creating the GUI and constantly having to cut it up and put in new features has helped me learn more about how to put things where I want them, and how to be more modular with my code as to avoid future pains if something doesn’t work out. Really even during the TCP to HTTP switch I didn’t have to edit much of the GUI to make it work, since it was so modular in the first place.


**Josh**

Working in Android Studio was all new to me. I had some brief experience in mobile app development but that was using Swift. While the back-end was developed using Java, I had to research and learn the Android libraries and how to develop the UI for the app. Part of the reason I decided I wanted to create the app was to show that I can develop new skills on my own.

Going into the project, I was very weak in data communication with my only experience really being the data communication class that I struggled through. With it being such and important part of this project, I got a lot practice using TCP and HTTP. Since the desktop application was developed using python, all of the code for the mobile app had to be written separately only using the desktop app as a basic outline for the methods needed to send and receive data. I believe rewriting these methods from scratch greatly improved my abilities and understanding in data communication.

**Jamie**

I think there are two main takeaways I've learned from this project. First, my experience with python has increased and made me much more proficient in programming this language. Beforehand, I had minor exposure with Python and now I no longer need to look up methods and syntax online as I program. That was a huge plus for me. The second takeaway I had was becoming more proficient with an outside library and using it for UI changes. I'm definitely more proficient with how to design a pleasing interactive layout. 

# SE Code of Ethics and Professional Practice

**Principle 1: PUBLIC**

_1.01. Accept full responsibility for their own work._

With the tasks in ZenHub listing which member has accomplished what, everyone can take responsibility for their tasks.

**Principle 3: PRODUCT**

_3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose._

By working together to set tasks for this project, each member should have tasks they are capable of completing in a timely matter.

_3.03. Identify, define and address ethical, economic, cultural, legal and environmental issues related to work projects._

Since the project is related to moving data across a connection, it was important for the group to read up on and understand the legal issues surrounding music streaming and sharing.

_3.07. Strive to fully understand the specifications for software on which they work._

At the beginning of the project each member was given a chance to read up on the code, play with it, and then later when meeting as a group, ask questions about its functionality.

_3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work._

By using ZenHub to track all issues and bugs within the code, we’ve kept careful documentation of all problems and their solutions.

**Principle 7: COLLEAGUES**

_7.03. Credit fully the work of others and refrain from taking undue credit._

By using ZenHub to track tasks and assigning members to those tasks, we can track who did what for the project.

_7.04. Review the work of others in an objective, candid, and properly-documented way._

By allowing each member to keep track of their own branches of code, everyone can see what everyone else is doing, and offer fair feedback about anything they see.

**Principle 8: SELF**

_8.05. Improve their knowledge of relevant standards and the law governing the software and related documents on which they work._

By meeting as a group and discussing the legal issues surrounding the project, we’ve increased our knowledge as a group.

# Teamwork Reflection

At first there were no team meetings beyond one or two irregularly scheduled ones. There was a severe lack of communication between members, and some confusion on what tasks needed to be done. At this point teamwork was hardly there. However, after sprint one mandatory meetings were set once a week, where as a group we could discuss tasks each member should complete, and what they had accomplished so far. This lead to better understanding of where each member was in their own work, and allowed others to pursue more worthwhile tasks. Once these tasks were in place, teamwork started to pull through, and work became more evenly distributed. By switching to using the slack channel as our main communication line, everyone was encouraged to participate in the discussions going on, and respond to any inquiries. For the second sprint and beyond team members were given separate tasks to fulfill so that it could all come together in the end, but not have the project fail if one member could not complete their part. Josh was tasked to work on an Android application for the project, Cody continued to enhance the back end and work on the UI, and Jamie was tasked with creating a better UI rather than the one that was being used to test. For any future capstone team it’s clear to see that teamwork is an essential part of a successful project, as the lack of it will cause a host of problems.


# Conclusions


At the end of the semester the team was able to successfully create a music streaming application with multiple platforms. Python paved the way for a desktop application by using wxPython, requests, and other API’s. A web application was created with HTML and plain javascript, using AmplitudeJS to power many of its functions. In addition, an android app was developed with java in order for SounderKin to be on mobile applications. Users can use these different methods to stream their home library to themselves, avoiding ads and other inconveniences. Hopefully, regardless of platform, SounderKin can offer a solution to any user. Though this project isn’t fit for actual deployment, it can be seen as a testament to the dedication of its developers, and how to create a full fledged solution to a proposed problem. 

**Major Challenges**

One of the biggest hurdles for the team as discussed before was teamwork. Poor scheduling and communication led to a series of problems that cascaded onto one another. It wasn’t until the group got together for mandatory meetings that things turned around.

Another big challenge was when the project switched from TCP to HTTP. this process required the back end to be almost entirely rewritten, since most of it relied on custom TCP communication. The server was entirely remade except for the directory building process, which thankfully was exempt from the TCP problem. The client had commands moved around and shuffled, managing to keep more of the original code, but a good portion of it was still changed. All of this work was a huge time sink over the course of sprint 3, taking away time from other tasks. However, the end result was something much more efficient and streamlined. 

**Future Work**

The future of SounderKin certainly lays in the open source direction. Since it now uses a more common protocol, it will be easier for others to understand. Many lacking features such as security could be added to the application, and possibly one day turn it into something deployable, rather than a demo as it is. With other knowledgeable and interested developers, it could be very exciting to see where SounderKin goes in the future. 

**Keys to Success**

A big factor of success at GVSU is being able to be independent, not necessarily from your peers, but from the classes themselves. Being able to learn things on your own is something each class will expect of you, and capstone is the culmination of that process. Any different technology could land on your feet, and it’s just as likely there won’t be someone to teach you it as there would be. As per the syllabus itself, you’ll be using platforms you won’t be taught, but will be expected to know how to use them. This will likely lend itself to real world development, where the thing you’re working on may have no official documentation, or have no supervisor. Another factor would be to work together if possible. The amount of work expected from two or one hardly changes, and a partner can be an ideal sounding board when you run into an issue that you can’t figure out. To create a successful capstone project you must work together as well as be invested in the project and be able to teach yourself new material with or without outside intervention.




