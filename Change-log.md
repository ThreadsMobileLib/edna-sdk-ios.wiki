## 2.48.3 `integration`
* Method added `reloadHistory` - manual redownload of the history. As an example in the demo-app the method is called upon app opening when the notification is tapped
* Example of integration is improved to avoid crashes - see [Integration - Configuration of push-notifications](https://github.com/ThreadsMobileLib/threads-sdk-ios-releases/wiki/Integration#configuration-of-push-notifications), methods`didReceiveRemoteNotification:fetchCompletionHandler:` and `userNotificationCenter:willPresentNotification`

## 2.48.2 `integration`
*  The version scheme is changed to 3 digits X.Y.Z, because of limits in AppStore

## 2.48.0.2 (published in the branch integration)
* Project moved to `Swift5.0`
* Library update `MFMSPushLite`
* Dependency removed `URLEmbededView`
* The bug of rare crash due to erroneously empty messages fixed

## 2.48.0.1 (published in the branch integration)
* The authorization of history request improved- signature added clientID - `[Threads  setClientIdSignature: (NSString*) clientIdSignature]`. see [Integration- Threads configuration](https://github.com/ThreadsMobileLib/threads-sdk-ios-releases/wiki/Integration#threads-configuration)
* Support added Xcode10.2

## 2.48.0
* Typing spy added
* Display of operator department added, activated by `navigationBarSubtitleShowOrgUnit` (by default disabled)
* **Important:** Dependency added `pod 'ReactiveObjC'`
* Bug fixed: error leading to wrong display after outgoing communication
* Bug fixed: freeze when search is launched
* Timeout of image upload added
* Bug fixed: the non-disappearance of download indicator