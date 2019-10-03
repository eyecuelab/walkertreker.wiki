> “Have you tried turning it off… and throwing your computer through the window?” - Stuart

# MVPs: Get Ready for These Most Valuable ~Players~ _Tools_!
  
## 1. Above all else:
There are many errors that happen because of **connection time-outs when you the app is loading**. This is not because your project is broken! This could happen when:
* building the initial JavaScript bundle, or when you close your connection
* starting/shutting down the debugger
* starting/shutting down the toggle inspector

### If you see any of the following screens: 
<img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-dev-server.JPG" alt="error-dev-server" width="23%" height="auto"> <img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-runtime.JPG" alt="error-runtime-debugging" width="23%" height="auto"> <img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-tryagain.JPG" alt="try-again" width="23%" height="auto"> <img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/error-reload-bridge.JPG" alt="error-reload-bridge" width="23%" height="auto">
### --> _Hit Reload JS or Hit Try Again!!!_
### --> _Do it multiple times!!!_

## 2. Fixing Mystery Bugs
If there are errors with imports, or something is not loading or something's missing, this is: 
* **either due to actual errors in the code base** 

--> In this case the error message will point to the issue (and you should hunt down that bug!)
* or possibly **some error in your in your package-lock or node_modules**. 

--> In the second case, it's typically a good idea to:
1. **delete node_modules and try rebuilding the bundle.** 
2. **If that doesn't work, try also deleting package-lock.json and running `npm install`.** 
3. **And start expo [with a cleared cache](https://github.com/eyecuelab/walkertreker/wiki/Something-Not-Working%3F-Common-Errors#4-getting-a-fresh-bundle-for-expo) `expo start -c`**

The package-lock contains all the versions of your dependencies' sub-dependencies, so re-installing can refresh the project in a positive way. There's also opportunity for a fresh install to break your project's inter-dependencies.

_**Regardless, it's usually always a good first measure to delete + reinstall node_modules and/or package-lock.json.**_

### Case Study To Prove My Point
In the upgrade from Expo SDK 34 to SDK 35, I got an error that crashed the project. It said it could not load our custom fonts, check that we are importing Font.loadAsync. I checked and rechecked: app.json reflected the current state of the project, Font.loadAsync was being called properly, there were no cited breaking changes with Fonts in the documentation about upgrading in Expo SDK 35, and I did not change any code that would cause this break.

--> The solution? **Delete node_modules and package-lock.json, reinstall, start expo with a [cleared cache.]((https://github.com/eyecuelab/walkertreker/wiki/Something-Not-Working%3F-Common-Errors#4-getting-a-fresh-bundle-for-expo))**

## 3. Check Your Endpoints
This is self-explanatory. If you are running the api locally, make sure your database servers are running. See the section on [endpoints](https://github.com/eyecuelab/walkertreker/wiki/Setting-up-Your-Dev-Environment#3-connect-to-the-api-remote-or-local).

## 4. Getting a Fresh Bundle for Expo
When you build your JS Bundle and send it over to your Expo-Client App, it keeps a copy of that bundle locally on your phone. Expo does this to speed up development. If you notice that you are not seeing changes you've made, or you want to be certain you are loading up your latest bundle make sure to do the following:
* Before you run `expo start`, make sure the Expo-Client App is shut down, not just back-grounded.
* Consider using **`Expo start -c`**. This `-c` option clears the Expo cache. It takes longer to load the bundle, because it is no longer building off of the cache.

## 5. Case Study: Two Common Warnings & Their Solutions
### Unrecognized Websocket Connection
<img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/warning-WebSocket-connection.png" alt="warning-websocket-connection">

This warning happened to us since day 1. See this [Github thread](https://github.com/socketio/socket.io-client/issues/1290) for more discussion. We followed a solution suggested in that thread:
* `npm un socket.io-client`
* `npm i socket.io-client@2.1.1` Running this install makes sure the package version is exactly at 2.1.1, which seems to not throw the warning.

### Accessing View Manager...
<img src="https://github.com/eyecuelab/walkertreker/blob/doc-pics/warning-view-manager.png" alt="warning-view-manager">

This warning happened when we upgraded from Expo SDK 34 and to SDK 35. See this [Github thread](https://github.com/kmagiera/react-native-gesture-handler/issues/742) for more discussion. We followed a solution suggested in that thread:
* make sure you have the latest expo-cli (if you have >=3.1.0, you can skip this) `npm i -g expo@latest`
* remove your node_modules and package-lock.json (just to be sure)
* check if you have `react-native-gesture-handler` listed already (if so **remove it**) `npm un react-native-gesture-handler`
* use expo to install the appropriate version `expo install react-native-gesture-handler`
* start expo with a clean cache `expo start -c`

### Check Out the Section on [Debugging](https://github.com/eyecuelab/walkertreker/wiki/Debugging) 
### Good Luck!