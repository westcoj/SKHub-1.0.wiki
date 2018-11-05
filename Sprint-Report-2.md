Team SounderKin Sprint Report Two

Cody W, Jamie P, Josh K
 
**Overview**

***

Team Sounderkin is aiming to provide an application that can be used to play music from home, anywhere. By using a self-hosted server application and paired client application this functionality can be brought forth. The application does not provide server hosting functionality, and that is left up to the discretion of the user. User’s will be able to experience an ad-free streaming service on their device and have access to their own media. By setting music directories on their host machine, a user will be able to access that content through these applications, as well as setting up playlists and other common functions attributed to media players.

This report describes the attributes related to sprint reports in the form of progress observations and reflections, problems encountered and projected progress.

** Intended Progress **

***

** Application Enhancements** 

Part of sprint two was taking the functioning app and adding in extra details that weren’t covered in sprint one. There were several features that needed to be added into the application, and some that were just wanted. A big feature that was needed was implementing a song cache, rather than just downloading every file that’s been requested. This would help save on memory space for the user and allow better control of distribution. Another enhancement was administrative control over the server from the client, and updating already existing client commands. Hopefully these would give a user greater control over their own application. Along with admin controls would come the need for security for the server, even if minor at best. There other minor enhancements made, but those were the two big steps for enhancing in sprint two.

** Application Fixes **

Another portion of sprint two for the application was fixing up various issues that came up during sprint one but were put to the side as development continued. Most of these were minor in stature, but presented big enough problems that they needed fixing during the less development heavy sprint two. These issues included playlist naming functionality, allowing for more generous names while protecting the user from messing with the underlying database. Another issue to fix was more clearly defining how the client tracks its songs in its song display. Other issues continued to pop up during this sprint as well, but most were easily fixed and aren’t worth discussing.

** Android Application **

Initially, what we wanted to accomplish in the second sprint was to have a runnable application with some of the basic features of of the PC application. The idea was to basically that using the Python code as an general outline for the android application, there would not be too much time spent on the design of the app. The app would be able to connect to a server, view a list of songs, download a song and play it.

** GUI Update **

The intended progress for the GUI this sprint was to create a more modern appearance by changing the appearance of the buttons, creating a song tracker, displaying the song title/artist, making an app logo, finalizing (not implementing) a file menu setup, changing the initial launch messages received, and creating the ability to show or hide the list of songs queued up. 

** Project Management **

Our goal for this sprint was to get on track as a team. Our previous sprint we did not function well together or communicate at all. We wanted to start documenting our tasks on ZenHub and keep better journals of our work. 


** Progress Observations **

***

** Application Enhancements **

Previously the application would download every file the server delivered, copying the file structure given from the server as well. These files wouldn’t be deleted, meaning the service acted more as a file server with optional media player. Now the application only stores up to a number of files determined by the client (the cache max) and downloads all files to the same place with only the index as a title. On closing, the app will go through and remove any files left over in the cache folder. This will help save memory space for the user, and is more properly in line with the product. Another big enhancement are client admin commands, which allow the client to make server modifications without being at the host machine. They can change different settings or force a restart or shutdown. Implementing this requires some form of security, which unfortunately did not get a lot of coverage time due to unavoidable issues. Still for right now the server requires the client to know a password in order to use the admin commands, but security beyond that is lacking. Other smaller enhancements include how the GUI connects on startup, now forcing the user to maintain a connection before any media will be played. Since the move to a limited cache model, this is a required feature.

** Application Fixes **

In sprint one the application would only allow specific playlist names, in part due to how the database interacted with the user. Now a regex is in place to clean user input for names, allowing a much wider array of playlist names to be used. In addition the client is much more clear on song tracking, going as keeping its place when the playlist is shuffled. Other minor fixes were implemented as time went on and they became relevant.

** Android Application **

The Android Application started development in the second sprint. As of now, much of the backend is completed, the only parts that did not get done for this sprint is the music player and cache. Unfortunately the UI did not make a lot of progress. Most of the current UI exists solely for testing the backend functions. 

** GUI Update **

Most tasks went to plan. There were two tasks that were not entirely finished for this sprint. There was an issue that arose with tracking song progress which will be mentioned below. The other task that was not entirely finished was displaying the song title and artist. That task does have some work done on it so far though. There’s some code that was not incorporated into this sprint due to it only being half ready. Since there was some work done on it though, it deserves to be mentioned. Now it needs to be finalized for next sprint. Part of the reason this task was slowed down was due to an issue with my personal machine and running into errors when trying to load music into the application. That will be taken care of during the next sprint though. 

** Project Management **

The team picked up any and all slack from last sprint’s work. We created ZenHub tasks, split our work evenly, and all contributed in our own way. We ended up exactly where we wanted for the end of Sprint 2. 

** Problems Encountered **

***

** File Location Issues **

When updating the code for sprint 2 in various locations I was consistently running into errors revolving around the application not being able to find the files it required to run. Previously this wasn’t an issue, but something went wrong and I’m still not sure exactly what. First after the server was given the ability to restart or shut itself down via client commands, it started having trouble finding its own ini file for updating. This issue was made harder to fix since the code would actually work with updated ini data, but not show it in the actual ini file. Due to the way the code works, changes to files aren’t explicitly made until everything has run its course in order to save cycles. So troubleshooting this became more difficult since the code actually worked despite the ini not being updated. Eventually I changed the code so that when updating the current working directory for the method to find song files in a given directory, the old path was save and reverted back to at the end of the same method. Another issue was when building the executable, it wouldn't place files in the correct directory, instead putting them elsewhere. To fix this I just had to swap the method I was using to get the current working directory. Getting the actual working directory rather than the executing location.

** GUI Update **

Originally when the idea of song tracking was being implemented, I tried using the built in feature that comes with wxPython’s slider. This allowed for labels to be placed on the ends of the slider that automatically updated with progress. However, the number were int’s and I was having a hard time changing them to automatically update as a float with the song’s progress. This meant the numbers that track the song’s progress could not be displayed used this built in feature. Instead, they will have to be their own object within the display. Then there was also the issue that you need to wait for the song to completely download before knowing how long the song actually is. This issue is still being worked out and will likely be finished in Sprint 3. 

** Projected Progress **

***

** Application Enhancements **

The biggest next step for the application in sprint 3 is going to be changing how the media player takes in files. Rather than have it download a song and play it, the idea will be to feed it data and play continuously. Creating a streaming player is important to give the final functionality of the application. Implementing better security standards will also be a part of sprint 3, hopefully expanding it beyond the admin functionality. Anything else will take a backseat to these until a better idea of the time to complete them is gotten.

** Application Fixes **

While nothing major stands out now, it’s inevitable that more issues will stand out as the application comes close to finishing. Sprint three will more focus on guarding against erroneous user action to the best of the applications abilities. Any issues that may pop up during this sprint will have to be taken care of in this sprint, so there will be a good deal of effort put into squashing anything that appears.

** Android Application **

For sprint 3, the goal is to finish the backend, and create a usable UI. The application should be able to download and play music while storing recently played files in the cache. The UI should offer similar capabilities to the pc app but will likely not include some features such as admin commands.

** GUI Update **

The next sprint will mainly focus on making the playlist window appear modern like the main screen and incorporating any unfinished changes within sprint 2. Next, the file menu will be finalized and have all working components. 

** Burndown Chart **

Located [here.](https://imgur.com/a/0sHLL0m)

***

** Conclusion **

Progress for sprint two has been steady, if a bit slow due to unavoidable interruptions, but overall it’s satisfactory. Team communication has gone up considerably and has made chunking the project and working together much easier. Work was also split more evenly and clearly so tasks were not ambiguous, leaving people unsure what to work on. We also improved incredibly on the documentation we did on ZenHub. We also managed to document our tasks well enough to achieve a passable burndown chart. The applications itself performs as expected at this point, minus one or two details that can be implemented in sprint 3. The implementation of fixes and enhancements has gone well for the application, and no major problems have appeared. Our focus at this point is improving on what we already have and determining if there are any ‘extra’ or interesting features we could add that would improve the user experience. 
