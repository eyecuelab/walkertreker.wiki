Note: BackgroundFetch and TaskManager is working across all SDK versions, but at the time of writing this, the Pedometer API is non-functioning on Android phones. Within the `stuart-bgFetch` branch, Expo is run on SDK 33. This was done to allow for further development which was not stable enough to keep. Further discussion is below.

BackgroundFetch and TaskManager 

These two modules are very closely linked in Expo, with the BackgroundFetch module running TaskManager Native API under the hood. The way the logic is structured is that a background task is defined with `TaskManager.defineTask()` 

```javascript
TaskManager.defineTask(taskName, () => {
  try {
    const receivedNewData = // do your background fetch here
    return receivedNewData ? BackgroundFetch.Result.NewData : BackgroundFetch.Result.NoData;
  } catch (error) {
    return BackgroundFetch.Result.Failed;
  }
});
```

This is the task that is called outside of the App in the background. As per the Expo documentation, "It must be called in the global scope of your JavaScript bundle. In particular, it cannot be called in any of React life-cycle methods like .componentDidMount(). This limitation is due to the fact that when the application is launched in the background, we need to spin up your JavaScript app, run your task and then shut down — no views are mounted in this scenario." It is run as a Headless JavaScript background process on the phone system itself and therefor does not have access to the whole application and must have complete and self-sufficient logic to complete the task. 

Once the task has been defined, it must be registered with the system to appropriately hand it off as a background process. This is done by calling `BackgroundFetch.registerTaskAsync()`

```javascript
BackgroundFetch.registerTaskAsync(taskName, {
  minimumInterval: 60,
  stopOnTerminate: false,
  startOnBoot: true
}).then(() => BackgroundFetch.setMinimumIntervalAsync(60));
```