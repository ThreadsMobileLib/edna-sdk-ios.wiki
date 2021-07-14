- [Connection of several applications to a single server](#user-content-Connection-of-several-applications-to-a-single server)

- [Integration-of-several-chats-under-one-application](#user-content-Integration-of-several-chats-under-one-application)
  - [Start](#user-content-Start)
  - [Required chat opening via Push](#user-content-Required-chat-opening-via-Push)

## Connection of several applications to a single server

Threads supports connection of several applications to a single server. For that you need to set `appMarker` ID on server and in applications.
In iOS application: 
```
[Threads setAppMarker:  appMarker]
```
Any unique string can act as `appMarker`. `appMarker` shall be the same for the corresponding Android and iOS applications.

## Integration of several chats under one application

#### Start

To implement multichat it is necessary to set different `clientId` and `appMarker` of a client before each opening of the corresponding chat.

#### Example for chat 1 start:

<details open><summary>Swift</summary>

```swift
Threads.threads().setClientWithId(
    "CLIENT_ID_1",
    name: "CLIENT_NAME_1",
    appMarker: "APP_MARKER_1",
    signature: "CLIENT_SIGNATURE_1"
)
```
</details>

<details><summary>Objective-C</summary>

```objective-c
[[Threads threads] setClientWithId:@"CLIENT_ID_1"
                              name:@"CLIENT_NAME_1"
                         appMarker:@"APP_MARKER_1"
                         signature:@"CLIENT_SIGNATURE_1"];

```
</details>

#### Example for chat 2 start::

<details open><summary>Swift</summary>

```swift
Threads.threads().setClientWithId(
    "CLIENT_ID_2",
    name: "CLIENT_NAME_2",
    appMarker: "APP_MARKER_2",
    signature: "CLIENT_SIGNATURE_2"
)
```
</details>

<details><summary>Objective-C</summary>

```objective-c
[[Threads threads] setClientWithId:@"CLIENT_ID_2"
                              name:@"CLIENT_NAME_2"
                         appMarker:@"APP_MARKER_2"
                         signature:@"CLIENT_SIGNATURE_2"];

```

</details>

`THRAttributes` can be the same or different. More details on `THRAttributes` see in [Appearance and behavior setting](https://github.com/ThreadsMobileLib/edna-sdk-ios/wiki/Appearance-and-behavior-setting)

Important: `CLIENT_ID_1` and `CLIENT_ID_2` shall be different. Currently multichat with the same `CLIENT_ID` is not supported OOB. However the implementation of multichat with the same client is possible – contact your manager.

## Required chat opening via Push

It shall be checked that push belongs to Threads and `appMarker` shall be obtained from it. 

<details open><summary>Swift</summary>

```swift

func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
    // Check for application launched from notification
    if response.actionIdentifier == UNNotificationDefaultActionIdentifier {
        let userInfo = response.notification.request.content.userInfo
        if Threads.threads().isThreadsOriginPushUserInfo(userInfo) {
            let appMarker = Threads.threads().getAppMarker(fromPushUserInfo: userInfo)
            //Starting the aproriate chat for received appMarker
        } else {
            // Application launched from other notifications
        }
    }
}
```
</details>

<details><summary>Objective-C</summary>

```objective-c
- (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void(^)(void))completionHandler API_AVAILABLE(ios(10.0)){
    // Check for application launched from notification
    if ([response.actionIdentifier isEqualToString: UNNotificationDefaultActionIdentifier]) {
        NSDictionary *userInfo = response.notification.request.content.userInfo;
        if ([[Threads threads] isThreadsOriginPushUserInfo:userInfo]) {
				NSString *appMarker = [[Threads threads] getAppMarkerFromPushUserInfo:userInfo];
				//Starting the aproriate chat for received appMarker
        } else {
				// Application launched from other notifications
        }
    }
    completionHandler();
}
```

</details>