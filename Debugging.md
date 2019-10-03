### React Native has AWESOME debugging tools! We'll take a peek at Expo's remote debugging, but then focus mostly on React-Native-Debugger. 

# 1. Overview
Whether you are using Expo's tools or third-party debugging tools, you will need to turn on debuggin from the Expo-Client Dev Menu. Review information about the Dev Menu [here](https://github.com/eyecuelab/walkertreker/wiki/Serve-It-Up!#4-expo-client-dev-menu). Things to know:

**When you turn on Debug Remote JS:**
* Your bundle will immediately reload, so if you have your local state [set to clear](https://github.com/eyecuelab/walkertreker/wiki/Managing-Local-State#3-how-to-clear-persisted-state) and no specific [game loaded](https://github.com/eyecuelab/walkertreker/wiki/Managing-Local-State#2-loading-a-specific-campaign-and-player), where-ever you are at the moment in the app may just reset back to the New Player Sign Up screen 
* The app will move slower
* Debug Remote JS will stay on until you turn it off (even if you restart your bundle), as the settings are saved in the Expo-Client App
* If you are using React-Native-Debugger, you still need to turn on Debug Remote JS via the [Dev Menu](https://github.com/eyecuelab/walkertreker/wiki/Serve-It-Up!#4-expo-client-dev-menu)

# 2. Using Expo's Remote Debugger
When you select Debug Remote JS from the Dev Menu, Expo opens a webpage to `http://localhost:19001/debugger-ui/`. The same Developer Tools/Inspector Menu that you use for debugging webpages is now connected to your phone's app. Very straightforward. Check it out for yourself.

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/expo-debugger.png|alt=expo-debugger]]

# 3. Using React-Native-Debugger

icon 
https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd.png

initial port 8081
https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-initial.png

command-t
https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-command-t-port-19001.png

toggle inspector + RND
https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-toggle-inspector.png