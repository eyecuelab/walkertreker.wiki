> “Have you tried turning it off… and throwing your computer through the window?”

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

--> **In the second case, it's typically a good idea to delete node_modules and try rebuilding the bundle. If that doesn't work, try also deleting package-lock.json and running `npm install`. The package-lock contains all the versions of your dependencies' sub-dependencies, so re-installing can refresh the project in a positive way. There's also opportunity for a fresh install to break your project's inter-dependencies.**

_**Regardless, it's usually always a good first measure to delete + reinstall node_modules and/or package-lock.json.**_

## 3. Check Your Endpoints
This is self-explanatory. If you are running the api locally, make sure your database servers are running. See the section on [endpoints](https://github.com/eyecuelab/walkertreker/wiki/Setting-up-Your-Dev-Environment#3-connect-to-the-api-remote-or-local).

## 4. `Expo start` vs `Expo start -c`

## 5. Two common Warnings & their solutions

    TRY reloading js bundle
    start expo with cleared cache expo start -c
    check endpoints
    Socket Connection
    Timeout when loading bundle: refresh, refresh, refresh
