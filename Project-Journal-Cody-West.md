Total Hours: 150

***

8-28-18

Discussed with group ideas and planning for project (1 hour)

Worked on project prospectus (1 hour)

***

9/3/2018 

Set up github wiki, fixed up some of the prospectus. Made status report of what's needed for now. (1 Hour)

***

9/17/2018

Returned from trip abroad and spoke with team about new requirements. (1 hour)

***

9/18/2018

Shored up feasibility report since I returned from my trip. Added any information necessary. (2 hours)

***

9/19/2018

Cleaned up feasibility report for final production. (1 hour)


***

9/20/18

Cleaned up new code for project. Commenting and moving portions around for better readability. (2 hours)


***

9/21/18

Error checking and manual testing of cleaned code. Fixed any issues found. (3 hours)


***

9/22/18

Worked on Admin commands and Directory options for client and server. Recursive directory
functionality added. (3 hours)


***

9/25/18

Worked on new basic GUI, displaying music list, playlist file storage, media functionality, re-arranging client
code to mesh with GUI system (6 hours)


***

9/26/18

Worked on playlist settings, more GUI displays, shuffle functions, tinytag implementation, and lots of troubleshooting. Various encoding errors, everywhere. Tested over network before going back to local. Need to look at tinytag alternatives at is handles higher bit-rates poorly. (8 Hours)


***

9/27/18

Worked on TinyTag troubleshooting and researching. Odd error with certain bit rates and duration, made a workaround for now as other libraries for metadata aren't satisfactory. Fixed some issues in GUI methods, and cleaned up a little bit of code. (3 hours)


***

9/28/18

Researched database options and implementations. Tested out basic database functions for managing playlists. A couple code tweaks. (3 Hours)


***

9/29/18

Working on playlist mangagment through db and GUI. New and Delete functions completed. Edit will come later. (2 hours)

Testing out different UI options and layouts. Worked on playlist management and editing. Need to write a execute many method and see how that does time wise. (3 hours)

***

9/30/18

Worked on more playlist options, loading and better db performance times. Switched up GUI a bit to display more metadata, and fixed anything that broke. Considering a popup window or expanded tab for metadata display, which should be easy as switching the current display to a different frame.(3 hours)

***

10/6/18

Wrote up sprint report 1, fixed a couple bug issues from previous GUI changes. Tomorrow will look into getting what's written prepped for easy distribution and creating presentation, code will likely only work on Windows OS. (3 hours)

Created presentation for sprint report 1, integrated report data. (1 hour)

***

10/7/18

Prepped code for deployment for the report tomorrow. Learned how to build executable and deploy them. (4 hours)

***

10/12/18

Met with josh for our meeting and went over various topics (see slack), also wrote up a quick description of the meeting for Jamie. (2 hours)

***

10/13/18

Commented and cleaned up a bit of the code so it's easier to understand. Though the GUI I don't want to spend too much time going over as its likely to change. (1 hour)

***

10/15/18

Group meeting, discuss weekly goals. (1 hour)

***

10/20/18

Made more detailed issues in git, modified playlist name entry to be more secure and accept various name entries. (1 hour)


***

10/22/18

Group meeting, discuss weekly goals. (1 hour)


***

10/24/18

Worked on user commands and admin commands process. Exit signal for server to escape listening loop. Modified various small parts of code. (2 hours)

***

10/27/18

Worked on admin commands from client to server. Exit, restart, and port changes. Issues with configparser came up, fixed those. (3 hours)

More work on commands. Stat commands and connection settings. Fix up random stuff that I found. (2 hours)


***

10/28/18

Worked on the song cache for the client, and how to handle files. Made edits to playlist management and added enhancements (shuffle now continues from song that was selected before). Made other small edits to streamline and fix issues (3 hours)

***

10/29/18

Met with group to discuss goals. (1 hour)

***

11/2/18

Looked over Jamie's code to understand any changes she made, and got her version of GUI working. Worked on combining my GUI edits with Jamie's to restore functionality. Fixed some minor errors, and other little things. (3 hours)


***

11/4/18

Worked on presentation material for sprint two. (2 hours)


***

11/5/18

Tested presentation code, found a few issues inside and fixed them. Implemented new connection set up and playlist song index placement functionality. Changed how server settings are changed and server restarted. (3 hours)


***

11/6/18

Met with Josh to discuss weekly and sprint goals. Jamie was unable to attend but called later on to discuss. (1 hour)


***

11/7/18

Met with the Professor who gave advice on options to add to the project and what to do about legal situations. (1 hour)


***

11/8/18

Fixed issue with local host connection, and integrated mutagen successfully to incoporate song duration. Streaming music however isn't going to be as smooth. Best option with current code is to download 10s chunks and play each one continuously, but I worry how that could be affected and create choppy playback. Plus it's a lot of cutting and putting back together. (3 hours)

Researched into alternative server protocols to use. Both SFTP or HTTP (with optional ssl) would be viable options. MediaCtrl comes with a load uri function so will need to test that. (2 hours)

More research into HTTP/FTP and secure options. Not sure if generating keys and certificates in app is something that should be done, need to get some advice on that part. Otherwise looks promising to change the server protocol. (2 hours)


***

11/9/18

Worked on the HTTP versions of the application. Managed to talk to the professor about what's expected regarding security, who said not to worry about messing with ssl for the scope of the project. Custom server now starts up and talks to http version of GUI/Client. Thankfully that wasn't too difficult to manage since most of the methods are modular. Seeking works by having files keep track of their own length, since the player doens't have that info itself. I'd like to try out other players and see if they're better at this. From what I've read the wx.MediaCtrl should support streaming from URI (and seems to do so), but the docs themselves don't say directly. Making sure that the client/gui could be used with any other http server by using file transfers, not just the custom one I made. (5 hours)


***

11/10/18

Worked on HTTP server code to be more robust and functional. Added console interaction and threading HTTP server for better feel. Will continue to work on this. (2 hours)

Continued work on HTTP settings. Better error catching and modifying code to work with standard http servers. (2 hours)

More work with HTTP files. Allowed for more customization options and started setting up batch download code. (2 hours)

Worked on more functionality, batch downloads now an option. Have to add batch loading in later. (3 hours)


***

11/12/18

Group meeting to discuss what was done and goals for this week. (1 hour)


***

11/13/18

Looked into web app possibilities and various node API's that could be used. (2 hours)

Started working on learning web app development and creating some basic functionalities. Interesting to work with but takes time. Server builds SKFiles array from given directory before launching. (3 hours)



***

11/14/18

Started learning CSS and HTML along with implementing a Amplitude.js player. Once i can build something linking the directory builder to properly feed Amplitude should be easy. But I've never done web development beyond graphic rendering, so it's taking time. Don't see the point in committing until I've got something usable.(4 hours)


***

11/15/18

Learning more about HTML/CSS and how Amplitude works. (2 hours)


***

11/16/18

Looked into react as an option, though I don't think I have the time it takes to fully understand react within the remaining capstone time. In addition, more elements will have to be built separately, so for now I'll come up with an acceptable looking node version, then if I can figure it out, move into react. (4 hours)


***

11/17/18

So from my understanding this won't be something I'm able to do all dynamically. I'll need to talk to someone more experienced tan me in web development. I can build the player with proper songs if I paste in a generated list, or I can build a list of files server side, but then I have to build the elements one by one. The first option is preferred, but maybe someone knows something I don't. (2 hours)


***

11/23/18

On vacation for break, but doing some work since we need to catch up. Managed to get some sort of webapp working, it won't look great but its there with limited functionality. If I had more time I could make something pretty decent, but I didn't have enough time or knowledge within that time. Need to work on the poster and sprint 3 report soon. Jamie's code is up but says not to download so I can't test it reliably yet. (5 hours)


***

11/24/18

Created sprint report and presentation (1 hour)

Did a bit of poster mock-up work so that can get done. Worked on the webapp and adding actual functionality to it. Loads only one list that can be shuffled or not, playlist building is possible, but other things are taking focus now. Site doesn't look great but it will do. Posted what I have to a new branch. (3 hours)

Worked on getting the web app ready for presentation, hard to get a feel for how its working with my bad connection. (2 hours)


***

11/27/18

Worked on fixing a few bugs in the GUI. Such as hotkeys not working and the new connection not detecting a valid connection. (2 hours)

Worked on fixing hotkeys and ended up making them unable to focus as other methods weren't 100% reliable. Changed a few other things. (2 hours)

Fixed up settings page so that it has error checking, proper default values, and actually reports entered values back to client. It works now (1 hour)


***

11/29/18

Some basic clean up of some code, and removed redundant new connection option. Implemented time tracking ability. (1 hour)

Added slider click functionality. It took so little time to do it's not worth putting a time in but wanted to record its done. Used code from stack, linked it in the comments.

Worked on batch files downloading incorrectly. Should all be fixed now, error came from filenames and album names. I don't think implementing a batch loader will happen in the course of the project. (1 hour)


***

12/1/18

Going through main app and doing a better job of commenting methods and classes. (1 hour)

Some work on the web app, created a custom progress bar and added marquee functionality to any titles too long for the player. (2 hours)


***

12/2/18

Added playlist functionality to web player. Accidentally added folder to folder so had to delete that. (2 hours)


***

12/5/18

Added buffered progress bar to WebApp and fixed some playlist options. (1 hour)

Adding some different buffered functionality to web app. Setting up webapp to run for tomorrows presentation, as well as setting up my own tablet to run the server and GUI if need be. For the duration of the presentation I will try to also run a server at home. (2 hours)


***

12/6/18

***

Worked on creating the final report for the project (3 hours).


***

12/8/18

Misc work for final checklist, moved final report to GitHub. (1 hour)

***

12/9/18

Worked on video materials and created video. (2 hours)

***

12/11/18

Last minute work on lightning talk and prepping demo material (1 hour)