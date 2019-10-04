Note: BackgroundFetch and TaskManager is working across all SDK versions, but at the time of writing this, the Pedometer API is non-functioning on Android phones. Within the `stuart-bgFetch` branch, Expo is run on SDK 33. This was done to allow for further development which was not stable enough to keep. Further discussion is below.

BackgroundFetch and TaskManager 

These two modules are very closely linked in Expo, with the BackgroundFetch module running TaskManager Native API under the hood. The way the logic is structured is that a background task is defined with `TaskManager.defineTask(taskName, async () => {})`

```javascript
TaskManager.defineTask(YOUR_TASK_NAME, () => {
  try {
    const receivedNewData = // do your background fetch here
    return receivedNewData ? BackgroundFetch.Result.NewData : BackgroundFetch.Result.NoData;
  } catch (error) {
    return BackgroundFetch.Result.Failed;
  }
});
```