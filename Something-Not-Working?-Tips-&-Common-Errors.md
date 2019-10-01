> “Have you tried turning it off… and throwing your computer through the window?”

# MVPs: Get Ready for These Most Valuable ~Players~ _Tools_!
Here's a list of common errors, and general suggestions on what to do when developing with Expo.

## 1. Reload JS / Try Again
There are many errors that happen because of **connection time-outs when you the app is loading**. This is not because your project is broken! This could happen when:
* building the initial JavaScript bundle, or when you close your connection
* starting/shutting down the debugger
* starting/shutting down the toggle inspector

### If you see any of the following screens: 
<img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-dev-server.JPG" alt="error-dev-server" width="23%" height="auto"> <img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-runtime.JPG" alt="error-runtime-debugging" width="23%" height="auto"> <img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-tryagain.JPG" alt="try-again" width="23%" height="auto"> <img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-reload-bridge.JPG" alt="error-reload-bridge" width="23%" height="auto">
### --> _Hit Reload or Hit Try Again!!!_
### --> _Do it multiple times!!!_

## 2. Deleting Node_Modules / Package-Lock.json / `Npm Install`
If there are errors with imports, or something is not loading or something that's missing, this is: 
* **either due to actual errors in the code base** (and you should hunt down that bug!)
* or possibly **some error in your in your package-lock or node_modules**. 

### It's typically a good idea to delete node_modules and try rebuilding the bundle. If that doesn't work, try also deleting package-lock.json and running `npm install`. The package-lock contains all the versions of your dependencies' sub-dependencies, so re-installing can refresh the project in a positive way. There's also opportunity for a fresh install to break your project's inter-dependencies.

_**Regardless, it's always a good measure to delete + reinstall node_modules and/or package-lock.json.**_

## 3. Pro-Tip: Get a Fresh Start With Expo
When you load your project onto Expo-Client, it keeps it in its cache. If you find that you're updated code is not being shown on your phone, this is likely because Expo is booting up the project saved in its cache. There are two things to do about this: 
* When running `expo start`, make sure that your Expo-Client App is shut down, not just back-grounded. Doing this ensures that Expo is not just rerunning the project you already have loaded.
* Try booting your project by running `expo start -c`. This clears Expo's cache. Your project will take longer to load, because it needs to build the project from scratch.

## 4. Check Your .env Endpoints
This is self-explanatory: make sure that your endpoints are pointing where they should. To set up your local api and database, head over to the [walkertrekker-api wiki](https://github.com/eyecuelab/walkertrekker-api/wiki). To review font-end endpoints, checkout out [Connect to the api: remote or local](https://github.com/eyecuelab/walkertreker/wiki/Setting-up-Your-Dev-Environment#3-connect-to-the-api-remote-or-local).

## 5. Two common warnings and their solutions
### Websocket connection warning
<img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/warning-WebSocket-connection.png" alt="websocket-connection-warning">

We dealt with this the majority of our development. See this Github [thread](https://github.com/socketio/socket.io-client/issues/1290). The solution as per the thread was to run:

`npm un socket.io-client`

`npm i socket.io-client@2.1.1`

### View Manager warning
<img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/warning-view-manager.png" alt="view-manager-warning">

This warning popped up after moving from Expo SDK 33 to Expo SDK 34 & 35. See this Github [thread](https://github.com/kmagiera/react-native-gesture-handler/issues/742). The solution as per the thread was to run:

`npm un react-native-gesture-handler`
 
`expo install react-native-gesture-handler`

## Good Luck!
