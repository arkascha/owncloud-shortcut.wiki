As always in owncloud two options exist to install the app: 

* If owncloud offers the app for installation from the app store then you can simply select it to do so. Owncloud will take care of downloading, unpacking and activating the app. This is not always the case, though. I never understood what this actually depends on. In my eyes this appears to be either random or depends on the phase of the moon. 

* You can always manually install the app by unpacking the code archive you downloaded. Take of these details: 
 * The app has to be unpacked into ownclouds "apps" folder side by side with all the other apps. 
 * The code has to be unpacked into a folder called "shortcut". 
 * The content of the folder must be readable by the http server or php engine owncloud is executed on. 

After this installation you have to activate the app. You can do that on ownclouds app page. After the initial activation the app is passive. You have to [configure](Configuration) it to be able to use it. 