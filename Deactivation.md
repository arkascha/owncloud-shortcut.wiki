The app follow a simple pattern: lean is good
That means that during the setup no additional assets are installed, no database tables are created, no configuration gets changed. Therefore nothing has to be undone if you want to deactivate this app again. 

Three options exist to deactivate this app: 

* simply remove the configured base URL from the apps configuration section on the admin page in owncloud. Without configured base URL the app is still installed and running, but no shortcut toggle button is created, so the app is completely invisible. So this is kind of a pause or stealth mode. Note however that the app is still active in background, so this should only be a temporary choice. 

* deactivate the app using ownclouds app page. This prevents the app from getting loaded in future although the apps code is still installed in your owncloud. So you can simply activate it again whenever you like. The app does not consume any processing power or network bandwidth any more. 

* deactivate and remove the app from your owncloud as offered on the app page. This step actually removes the apps code from your owncloud without leaving any traces. Note that owncloud requires wrote permission on file system level to be able to do so. If that is not the case then you can simply manually delete the apps folder in the file system. You should however take care to deactivate the app before doing so. 