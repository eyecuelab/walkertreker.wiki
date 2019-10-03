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
[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd.png|alt=react-native-debugger-icon]]

This tool has **a lot of great options and extensions/add-ons** that you can configure with your project to increase your debugging. I highly recommend that you read the [docs](https://github.com/jhen0409/react-native-debugger), download it, and learn how it works, because it is a powerful tool for native debugging. I am going to discuss some features of RND, point out two extensions, link to their github pages, and show the code in the project implemented to make the RND extensions run. 

### Features:
* **Small Red Box:** Logs Redux actions that have been run
* **Pink Boxes:** Options to view state + more in different formats 
* **Green Box:** View of component tree and different elements
* **Big Red Box:** The usual Developer Tools options

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-options.png|alt=react-native-debugger-options]]

### Toggle Element Inspector + RND
Remember the [Toggle Element Inspector](https://github.com/eyecuelab/walkertreker/wiki/Serve-It-Up!#4-expo-client-dev-menu) from Expo-Client's Dev Menu? toggle inspector + RND
[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-toggle-inspector.png|alt=react-native-debugger-options]]

### Redux DevTools Extension:
For **the small red box in the photo above** to output Redux's action types and state, we had to add a Redux DevTools extension to RND. Check out the docs [here](https://github.com/zalmoxisus/redux-devtools-extension#12-advanced-store-setup). Code was added in `walkertreker/src/store/index.js`, adding a middleware to the creation of the store. The picture below points out the details:
* **Red Box:** this highlights where a React-Native-Debugger (RND) middleware is created to track Redux 
* **Blue Arrow:** this points to where the RND and Sagas middlewares are combined and put into the store

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/apply-middleware.png|alt=redux-middlewares]]

### Network Inspect of Chrome Developer Tools Extension
### _NOTE: This Extension has its limitations, detailed in its [docs](https://github.com/jhen0409/react-native-debugger/blob/master/docs/network-inspect-of-chrome-devtools.md), and does break under certain circumstances._
This was added to inspect the packets of information going over the network. The picture below shows some of the detailed information this extension added to the debugging process. Go [here](https://github.com/jhen0409/react-native-debugger/blob/master/docs/network-inspect-of-chrome-devtools.md) to learn more about this extension.

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-network.png|alt=react-native-debugger-network]]

In the picture below, the pink box highlights the code added to `walkertreker/src/App.js` to implement this tool. 

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-network-traffic-code.png|alt=react-native-debugger-options]]

# 4. Installing and Running React-Native-Debugger
This follows the instructions in the [docs](https://github.com/jhen0409/react-native-debugger) with some added tips and explanations. React-Native-Debugger is a stand-alone app that you need to download and install.

To-Do:
1. Install RND: `brew update && brew cask install react-native-debugger`
2. Open the app. RND always starts listening on Port 8081. It should look like the picture below:

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-initial.png|alt=react-native-debugger-options]]

3. Hit `command-t` or `ctrl-t` to open a new window. This lets you select the Port that you want to listen on.
4. Type in Port 19001. This is the Port number that Expo's Remote Debug JS connects to.

[[https://github.com/eyecuelab/walkertreker/blob/doc-pics/rnd-command-t-port-19001.png|alt=react-native-debugger-options]]
