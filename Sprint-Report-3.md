## Team SounderKin Sprint Report Three
### Cody W, Jamie P, Josh K
 
# Overview

Team Sounderkin is aiming to provide an application that can be used to play music from home, anywhere. By using a self-hosted server application and paired client application this functionality can be brought forth. The application does not provide server hosting functionality, and that is left up to the discretion of the user. User’s will be able to experience an ad-free streaming service on their device and have access to their own media. By setting music directories on their host machine, a user will be able to access that content through these applications, as well as setting up playlists and other common functions attributed to media players.

This report describes the attributes related to sprint reports in the form of progress observations and reflections, problems encountered and projected progress.

# Intended Progress

### HTTP Back-End

The biggest goal in sprint 3 regarding the application was rewriting the back-end so that it used http protocol rather than a custom one. This means it will be easier for others to implement the application, but it also means the code will be more vulnerable. At the end of the sprint the idea was to have a working server that would work with the application, serving files and playing them properly. In addition streaming would be introduced and the application would hopefully be more robust.

### Web App Research and Development

In the spirit of providing a platform for multiple devices, a web app was suggested for the project. The goal for this spring was to research into the idea and see if it was feasible, and if so, come up with a more basic implementation. Different options would be looked into until one could be decided on.

### Android User Interface

For the Android app, the goal for this sprint was to design and implement a user interface. The app would be able to do everything the desktop app could do (create playlists, shuffle library, etc.) except for any admin commands. 

### Continued GUI Development

The goal for this sprint was to revamp the playlists page and it was successfully completed. Additionally the song title and artist was to be displayed along with the ability to track a song. Many additional small tasks and bug fixes were included among this. 

### Project Management

For the most part, we wanted to focus on wisely splitting up our tasks and assigning the right amount of work for ourselves over break. Otherwise, we have been doing a good job interacting as a team. 

# Progress Observations

### HTTP Back-End

The entirety of the server application had to be re-written, but luckily the parts referring to the ini files and the method for building a directory were reusable in the new server app. Instead of relying on building and reading custom messages from a TCP socket, the server now replies to proper HTTP requests. At this time it only responds to HEAD and GET messages, as allowing for others would most likely invoke security risks. The server can hand out the directory and any music files requested that it’s aware of. When the server builds its directory, it creates a directory.txt. If instead this file is built in a standard HTTP server already in use, the client application can work with that instead of the paired server application. The client also needed quite a bit of reworking, from changing how it loads files to introducing new API’s (such as requests) to handle the HTTP communications. In addition to this, another API, mutagen, was added in place of TinyTag which allows for more consistent tag reading, and for the ability to get song duration consistently.

### Web App Research and Development

For the research part of the web-app, several different options were looked into. Node, React, and vanilla javascript were all looked into to see if they offered what was needed for the application. Over the course of a week, each one was used for a little bit before moving onto the next. In the end, it seemed best to just use vanilla javascript since time was limited. Both Node and React would offer what was necessary, with Node or Angular offering a bit more server side. However, with only a week left of sprint three, and coming up on the end of the project, it seemed prudent to make something simpler that worked. The third week was dedicated to bringing together a simple web-app that would work, but this was slow going due to needing to learn how to develop for the web first. Currently by making use of a directory builder, the source files are included into the javascript file which runs in the browser. A single playlist runs through those songs, displaying what’s currently playing and the next 5 songs. The website itself isn’t anything impressive, but it works.

### Android Application

The Android application is mostly functional albeit missing some quality enhancements. The app allows you to connect to a server that hosts music, play music from a library of songs, and create and save playlists from the library.

### GUI Updates

The Playlist screen needed to be reworked in a few ways. Those include: minimizing the amount of clicks needed, making the editing experience smoother and less cumbersome, laying out the elements within box sizers so they are easily adjustable in the future, and including error prevention via user. Formatting the screen with box sizers was an easy yet cumbersome task. However, now it will be much more fluid incorporating items within the future without messing up the whole display. The editing experience has been narrowed down to one page. Including a drop down menu for source should allow for quicker access to specific songs. One of the more important parts was making sure every opportunity for a seg fault was taken care of. There were many but now the program should notify the user if they attempt to do anything wrong. 

I had trouble again attempting to play songs on my computer. We’ve tried trouble shooting the error and we’re just not sure why it happens. I’m going to keep looking into it, however to stop any more time loss on this tasks, there is sample code on how it should relatively end up working and it’s up on a separate branch. After this sprint, any testing relating to song playing will have to be done on another’s machine. 

Additionally, the file menu has been update. The program now has hotkeys to allow faster operations rather than clicking through the menu. Right click functionality is 90% done, however I’m having trouble accessing the values from within the song display. Research will need to be done to see if we should replace the list ctrl we use for it. The last task, editing the settings page, is also 90% done. 

### Project Management

As a team, we coordinated on an average to subpar level. We met up, discussed tasks, and effectively collaborated. However, it seems we all overestimated our capacity this sprint. We were very behind in our tasks this sprint. On the bright side, we know we will at least have work to continue on beyond this week before Project Day comes up. 

# Problems Encountered 

### Web Application Progress

There wasn’t much knowledge about web applications in the group, which meant having to learn a language and proper ways to develop for web. This consumed a lot of time for sprint 3, and meant there wasn’t a lot of time left over to work on actually creating app. Between having to understand the material and putting it together, only a simple application is working now, and there isn’t much time left to improve on it. In total there was only about 2 weeks to research and create the application, one of which was taken up by research, and the second of which was during thanksgiving break, and work had to be scheduled around that.

### Android Application

The major problem I ran into was when trying to switch over to the HTTP server, there would be no server response on my my machine. As a result I was not able to test or run any functions so unfortunately had to stick with the slower FTP server for this sprint. A lot of time was spent rewriting and attempting to debug these features that ultimately did not get used for this sprint, so as a result some of the other functions did not get fully completed. Outside of that, I may have been slightly ambitious with the app design and ended up running low out of time so the app is missing some quality improvements that I plan to add shortly after the sprint.

## Projected Progress

Sprint 3 is the final sprint for this project, though work may continue on the project afterwards. With the time left before the final presentation, everything will be about fixing any bugs that appear, and trying to uplift any user interfaces. There won’t be much time to add any functionality if any at all. Hopefully there will be enough time to get the application to a presentation ready state.


# Burndown Chart

![](https://imgur.com/Xd1avpL)

# Conclusion

This is the final sprint of the project, and so it should all be coming together now. The remaining amount of time should mostly be spent on bug fixing and prepping the code to be ready for final presentations. Progress was definitely made in this sprint, with the back-end being completely overhauled and running better than before. In addition it’s now more user friendly, using a protocol that is much more widely known.
Not only is the backend of the application more robust, but the front is is much more friendly now. The application GUI itself has been reworked and the application is available on multiple platforms now. The project seems to be fleshing out into a formal project now. 
