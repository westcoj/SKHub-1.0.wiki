Team SounderKin Sprint Report One
Cody W, Jamie P, Josh K
 

[Sprint One Presentation](https://docs.google.com/presentation/d/1OMC58CJgT8V3YEZrwDrnEIBrPuDBANmtcewkmJbS0HI/edit?usp=sharing)

**Overview**

***

Team Sounderkin is aiming to provide an application that can be used to play music from home, anywhere. By using a self-hosted server application and paired client application this functionality can be brought forth. The application does not provide server hosting functionality, and that is left up to the discretion of the user. User’s will be able to experience an ad-free streaming service on their device and have access to their own media. By setting music directories on their host machine, a user will be able to access that content through these applications, as well as setting up playlists and other common functions attributed to media players.

This report describes the attribute related to sprint reports in the form of progress observations and reflections, problems encountered and projected progress.

**Intended Progress**

***

This section will cover a report on the progress that was envisioned for the team to make over the course of sprint one. In light of the work done over sprint one and the previous goals this section will be broken down into four parts: research, server, client, UI, and project management.

**Research**

One of the main goals for sprint one was to finalize research on which API’s would come into use for the project. As of right now, barring future complications, this goal is completed. Several distinct decisions were made on API’s to use including, server protocol, UI interface, mp3 metadata access, and data storage options. It was important to nail down a decision fairly quickly in order to start programming with these API’s in mind. 

**Server**

For this part of the project, sprint one was about setting up a running server that handled data transfer nicely. The server should be able to handle requests from the client and commands from either the client or the host machine. Security was not in focus for this phase, though it is possible it will become a feature later. The server should be able to read a directory handed to it, and gather up any music files it finds, building a directory it can send to the client with relevant information. The server should also be able to recover from erroneous commands or fatal disconnects from clients. Since the server only ever holds a simple copy of a directory, storage options aren’t needed. The server should be able to start and run without user input after an initial start up.

**Client**

In sprint one the goal of the client application was to be able to handle data files appropriately. The client should be able to request a file from the server and handle various application settings commands. On connecting with a server of a given IP address the client should be able to obtain a directory copy that it can use to request the files it wants. The client should also be able to download a song and play it through a media player. Common options in media players should be available to the client such as, play, pause, next, previous, stop, and volume control. A simple and concrete system should be used by the client to keep proper track of files.

**UI**

In sprint one UI takes a back seat to the development of the client and server, but a simple UI is needed to properly test client functions. As of sprint one there are no UI plans for the server, and so the UI only relates to the client application. For that reason the goals of client are meshed with the goals of UI. In terms of the UI, the client should be able to take user input in managing media. Buttons for common functions should be available, such as play, pause, next, previous, and stop. Common settings should be available to the user for adjusting connections and related settings. The UI should make sense and be simple for sprint one. In the interests of future upgrades, it’s important for the code to be as modular as possible.

**Project Management**

In the interest of keeping up to date on the project and various goals, whatever options decided by the CIS 467 capstone course should be used. Any tasks and ideas to be added to the project should be tagged appropriately and managed as needed. In the case of rejected ideas, depending on the rejection reason, they should be dealt with accordingly.

**Progress Observations**

***

In this section of the report, the actual progress made in sprint one will be discussed. Goals that were met will be described in detail. Any items that weren’t met will be given a rundown and options exploring future progress regarding that goal will be reviewed.

**Research**

The research part of sprint one went smoothly overall. Preliminary decisions quickly lead into acceptance or rejection, and research continued after in case of a better option. Though the research phase lasted through the entirety of sprint one, it is probably for the betterment of the project. In future sprints it is likely that problems may occur, and further research into different API options may be necessary. TinyTag was chosen for manipulating mp3 metadata, as it includes support for a variety of other formats, though currently SK only supports mp3. SQLite is being used currently for database management as nothing more advanced is currently needed, and likely won’t be. SK is using wxPython for its UI and media functionality, since it provides both in one package and performs well enough.

**Server**

Server application development went well, with data transfer seeming to work flawlessly from the start. With TCP options many necessary options for data transfer were built in. The server was designed to be modular incase in the future a protocol change is decided upon. The main data functions of the server were built first, with other commands following suit. Currently the server uses os to record the directory its fed, meaning in order to support linux code changes will have to be made. The server is capable of reading an .ini file in order to set itself up and run without user input. On first run, the server will look for the ini, fail to find it, and ask for user input in order to create it. Currently either deleting this file or editing the values are the only ways to change the server settings. In this phase the server only communicates with the client when sending files or its directory listing. Administrative commands and security are not yet functional.

**Client**

When building the project, the client and server were built in tandem in order to facilitate maximum compatibility. The client however is much more defined in this stage than the server. Since the server runs without user input needed, it is a much simpler application to program. The client handles user commands and addresses them appropriately, either internally or towards the server. The client was developed in two stages. First a non UI version of the client was built, methods oriented around modularity. The all text based version of the client ensured that data communication was working properly, Any functions used by the UI go through the client in order to communicate with the server. Unfortunately with the way the media player we choose operates, testing it in a non-UI environment proved to be difficult. In order to keep track of files in the server directory, a seperate class was created, the idea being to give each song a unique index and path. The client can manage files by index, but when requesting a file, the server can use the appropriate path and send the right file. Currently the client merely copies the server directory structure. In future sprints when song “cache” is enabled, this will be fixed.

**UI**

The second phase of developing the client revolved around working with a basic GUI to ensure function capability. This is just as well since it’s much easier to work with the media player in a GUI environment. Currently GUI development has gone roughly alright. Widgets within wxPython work well enough for the task at hand, though placements can sometimes go awry. The GUI offers basic media player functionality and some more advanced features as well.Some issues arise with the interchanging of certain widgets, and more thorough testing will have to occur on later dates to ensure no bugs remain from this. Playlist and database functionalities were added on during this sprint, a single database using tables to store whichever playlists are created as well as the default. Widget progress in this sprint is satisfactory, but future sprints around GUI will need to focus on improvement.

Main Screen

![](https://i.imgur.com/ETbO3ZD.png)

Playlist Options

![](https://i.imgur.com/VzfuvvH.png)

Playlist Editing

![](https://i.imgur.com/EOiKdHh.png)

**Project Management**

Currently github remains the only method of project organization. Through commits is currently the only way of keeping tabs on progress. This needs to be fixed so that proper task tracking can begin and burn times can be represented as requested by CIS 468.

**Problems Encountered**
***
Many of the problems encountered in the first phase of development were encountered with the client and GUI sections. The server application worked without much issue for the majority of development. Since it’s task is relatively simple, this isn’t entirely unexpected. The only issue the server gave were some encoding errors, which won’t be a part of the final product regardless.

**TinyTag**

TinyTag worked very well right off the bat, producing mp3 metadata in readable and writable formats while not being too cumbersome. It supports multiple formats without needing to work around different headers and labels. However, once using a much larger music directory, it started spitting out errors. After a bit of work reading through the code and comparing files that gave errors, there seems to be a unique and rare issue with TinyTag computing song times for certain files with certain bitrates and song length. Currently there’s no fix for this, but it seems like a minor flaw at worst, and a workaround has already been added in. The TinyTag label for song duration isn’t used anyways, and once the actual file is transferred to the client, the labels are redundant regardless.

**wxPython**

The UI system didn’t necessarily have problems in regards to bugs. However, working with the widgets in wxPython can prove taxing when they come up short feature wise. Many functions had to be changed in order to operate with the information given by certain widgets, and other times widgets were swapped out to make use of either simpler or more advanced one. 

**Projected Progress**

***

**Research**

In future sprints it will be important to continue looking at other metadata options, since TinyTag has a current flaw and the code around metadata is highly modular. Other things to look into will include security options and encryptions for passwords. The server should be capable of having password blocked access both to the files in the directory and a higher level of admin access. Legality of sharing the server info and radio laws should also be looked into.

Main Goals for Sprint Two:
* Security options.
* Legal issues.
* Possible TinyTag fix or replacement.

**Server**

Once a security medium is decided upon, the server should gain that functionality. Ideally the server will have two different encrypted password checks. One for basic file access and one for admin access, so that a user may distribute their server to others without granting them full access to the server. More robust error prevention should be implemented, with optional logging and reporting added in.

Main Goals for Sprint Two:
* Robust error prevention and reporting.
* Administrative commands from client to access server.
* Password options for regular access and admin access.

**Client**

Many of the functions in the client application are able to be compacted and should be. Admin functions for control over the server should be implemented, and more general functions may be necessary depending on media player functionality. A non GUI version of the client isn’t something to be focused on anymore, and should be disregarded as a goal. There should be more robust error handling and reporting added in. Various functionality should be upgraded, especially in regards to playlists.

Main Goals for Sprint Two:

* Robust error prevention and reporting
* Administrative command functionality
* Upgrade functions, specifically playlists

**GUI**

As of now the base GUI form is functional, though not exactly well done. It will be important to have a professional looking GUI at the end, but function does trump form. Playlist functionality needs to be improved and cemented. The main display should be converted to an optional pane that displays on a button press, and should be sortable depending on title, artist, index, or album. A more robust settings menu should be put into place, and all options should be available. The player should display both the artist and song title, and possibly be customizable on what it shows. This will likely be the biggest focus of sprint two.

Main Goals for Sprint Two:
* GUI display changes.
* Playlist functionality updates.
* Appropriate settings menu and other menus.
* GUI facelift.

**Conclusion**
***
The progress made in sprint one overall is satisfactory. The largest issue was team coordination and project management, which are sorely in need of work. Without this, all the work will be unorganized, and members won’t be able to know what others are doing. The current applications perform the basic tasks they are meant to, with the client going a bit beyond with access to playlist functionalities. The GUI is functional if a bit rigid, but performs tasks in tandem with the client quite well. The hidden index used to track songs is proving to be a satisfactory way of keeping track of files, though can be a little difficult to keep track of once shuffling and playlist selections begin. The focus of sprint two is likely going to be error performance for the client and server applications, and the GUI getting more function updates.
