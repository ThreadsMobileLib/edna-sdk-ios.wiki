Instruction on Threads SDK connection in the application. Examples are presented using `Objective-C` and `Swift`

- [Connection](#user-content-Connection)
- [Configuration](#user-content-Configuration)
- [Push-notifications setting](#user-content-Push-notifications-setting)
- [Сlient setting](#user-content-Сlient-setting)
- [Chat opening](#user-content-Chat-opening)
- [What’s next?](#user-content-What’s-next)

## Connection

`Threads` depends on `MFMSPushLite`, they are supplied together

* CocoaPods (`MFMSPushLite` will be connected automatically)
  ```ruby
  pod 'Threads'
  ```
* For manual connection - `Threads SDK` and `MFMSPushLite` are located in [Frameworks](https://github.com/ThreadsMobileLib/threads-sdk-ios-releases/tree/master/Frameworks)

## Configuration

For method `application:didFinishLaunchingWithOptions:` configure Threads and register a device for PUSH-notifications receiving.  
Threads provides two configuration methods:  
* `configureThreadsGateTransportProtocol` - new, faster messenger protocol
* `configurePushTransportProtocol` - former protocol, for backward compatibility

<details open><summary>configureThreadsGateTransportProtocol - Swift</summary>

```swift
import Threads

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    
    // Step 1: Configure Threads Framework
    let threads = Threads.threads()
    threads.isDebugLoggingEnabled = true
    
    threads.configureThreadsGateTransportProtocol(
            with: self,
            webSocketURL: URL(string: "WEBSOCKET_URL")!,
            providerUid: "PROVIDER_UID",
            historyURL: URL(string: "HISTORY_URL")!,
            fileUploadingURL: URL(string: "FILE_UPLOADING_URL")!)
    
    // Step 2: Register device for remote notifications
    if #available(iOS 10.0, *) {
        UNUserNotificationCenter.current().delegate = self
    }
    Threads.threads().registerApplicationForRemoteNotificationsStandartOptions(authorizationStatusDenied: {
        // Handle deny notifications
    }) { deviceToken in
        // Handle received device token if needed
    }
        
    return true
}
```
</details>

<details><summary>configureThreadsGateTransportProtocol - Objective-C</summary>

```objective-c
#import <Threads/Threads.h>

@interface AppDelegate () <UNUserNotificationCenterDelegate, ThreadsDelegate>
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    // Step 1: Configure Threads Framework
    Threads *threads = [Threads threads];
    threads.isDebugLoggingEnabled = YES;
    
    [threads configureThreadsGateTransportProtocolWithDelegate:self
                                                  webSocketURL:[NSURL URLWithString:@"WEBSOCKET_URL"]
                                                   providerUid:@"PROVIDER_UID"
                                                    historyURL:[NSURL URLWithString:@"HISTORY_URL"]
                                              fileUploadingURL:[NSURL URLWithString:@"FILE_UPLOADING_URL"]];
    
    // Step 2: Register device for remote notifications
    if (@available(iOS 10, *)) {
        [UNUserNotificationCenter currentNotificationCenter].delegate = self;
    }
    [[Threads threads] registerApplicationForRemoteNotificationsStandartOptionsWithAuthorizationStatusDenied:^{
        // Handle deny notifications
    } completionHandler:^(NSData * _Nullable deviceToken) {
        // Handle received device token if needed
    }];
        
    return YES;
}
```
</details>

<details><summary>configurePushTransportProtocol</summary>

```swift
threads.configurePushTransportProtocol(
            with: self,
            productionMFMSServer: true,
            historyURL: URL(string: "HISTORY_URL")!,
            fileUploadingURL: URL(string: "FILE_UPLOADING_URL")!)
```
```obj-c
[threads configurePushTransportProtocolWithDelegate:self
                               productionMFMSServer:YES
                                         historyURL:[NSURL URLWithString:@"HISTORY_URL"]
                                   fileUploadingURL:[NSURL URLWithString:@"FILE_UPLOADING_URL"]];
```
</details>

Parameters are obtained from your manager:
* `WEB_SOCKET_URL` - URL of connection to chat socket
* `PROVIDER_UID ` - application ID in socket
* `HISTORY_URL` - URL of history uploading
* `FILE_UPLOADING_URL` - URL of files uploading

## Push-notifications setting

Next, you need to implement the system delegate methods to work with push notifications.

<details open><summary>Swift</summary>

```swift
// MARK: - Remote Notifications

func application(_ application: UIApplication, didRegister notificationSettings: UIUserNotificationSettings) {
    Threads.threads().applicationDidRegister(notificationSettings)
}
    
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Threads.threads().applicationDidRegisterForRemoteNotifications(withDeviceToken: deviceToken)
}
    
func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
    Threads.threads().applicationDidFailToRegisterForRemoteNotificationsWithError(error)
}

// MARK: - UNUserNotificationCenterDelegate
    
@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
    // Check for application launched from notification
    if response.actionIdentifier == UNNotificationDefaultActionIdentifier {
        let userInfo = response.notification.request.content.userInfo
        if Threads.threads().isThreadsOriginPushUserInfo(userInfo) {
            // Application launched from Threads notification
        } else {
            // Application launched from other notifications
        }
    }
    completionHandler()
}

```
</details>

<details><summary>Objective-C</summary>

```objective-c
#pragma mark - Remote Notifications

- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings {
    [[Threads threads] applicationDidRegisterUserNotificationSettings:notificationSettings];
}

- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
    [[Threads threads] applicationDidRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
}

- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error {
    [[Threads threads] applicationDidFailToRegisterForRemoteNotificationsWithError:error];
}

#pragma mark - UNUserNotificationCenterDelegate

- (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void(^)(void))completionHandler API_AVAILABLE(ios(10.0)){
    // Check for application launched from notification
    if ([response.actionIdentifier isEqualToString: UNNotificationDefaultActionIdentifier]) {
        NSDictionary *userInfo = response.notification.request.content.userInfo;
        if ([[Threads threads] isThreadsOriginPushUserInfo:userInfo]) {
            // Application launched from Threads notification
        } else {
            // Application launched from other notifications
        }
    }
    completionHandler();
}
```

</details>

When using PushTransportProtocol, the following methods shall be added:

<details><summary>Swift</summary>

```swift
// MARK: - Remote Notifications
 
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any]) {
    Threads.threads().applicationDidReceiveRemoteNotification(userInfo)
}
    
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    Threads.threads().applicationDidReceiveRemoteNotification(userInfo) { state in
        completionHandler(.newData)
    }
}

// MARK: - UNUserNotificationCenterDelegate

@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
    Threads.threads().applicationDidReceiveRemoteNotification(notification.request.content.userInfo) { state in
        completionHandler([])
    }
}

```
</details>

<details><summary>Objective-C</summary>

```objective-c
#pragma mark - Remote Notifications

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
    [[Threads threads] applicationDidReceiveRemoteNotification:userInfo];
}

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [[Threads threads] applicationDidReceiveRemoteNotification:userInfo fetchCompletionHandler:^(THRMessageRecieveState state) {
        completionHandler(UIBackgroundFetchResultNewData);
    }];
}

#pragma mark - UNUserNotificationCenterDelegate

- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions options))completionHandler API_AVAILABLE(ios(10.0)){
    [[Threads threads] applicationDidReceiveRemoteNotification:notification.request.content.userInfo fetchCompletionHandler:^(THRMessageRecieveState state) {
        completionHandler(UNNotificationPresentationOptionNone);
    }];
}
```

</details>

## Сlient setting

Performed using method `setClientWithId:name:data:appMarker:signature:`

<details open><summary>Swift</summary>

```swift
Threads.threads().setClientWithId(
    CLIENT_ID,
    name: CLIENT_NAME,
    data: CLIENT_DATA,
    appMarker: APP_MARKER,
    signature: SIGNATURE
)
```
</details>

<details><summary>Objective-C</summary>

```objective-c
[[Threads threads] setClientWithId: CLIENT_ID
                              name: CLIENT_NAME
                              data: CLIENT_DATA
                         appMarker: APP_MARKER
                         signature: SIGNATURE];
```

</details>

Where:

- `CLIENT_ID` - unique client ID, mandatory parameter.
- `CLIENT_NAME` -  user name, optional parameter.
- `CLIENT_DATA` - json-string with client data, optional parameter.
- `APP_MARKER` - [[Multichat]] ID, if not used pass only null.
- `SIGNATURE` - authorized signature of clientId, optional parameter currently, check is activated on Threads server. Signature shall be generated on your authorization server based on clientId using private key RSA, and then shall be encrypted in Base64. See back-end documentation for overview of operation with signature.

### Client log-out

Log-out shall be performed when the application has to stop receive messages for a user.  
**Important:** At change of  `clientId` the automatic log-out is not performed.  
<details open><summary>Swift</summary>

```swift
Threads.threads().logout()
или
Threads.threads().logout(withClientId: clientId)
```
</details>

<details><summary>Objective-C</summary>

```objective-c
[[Threads threads] logout];
или
[[Threads threads] logoutWithClientId:client.id];
```
</details>
  

## Chat opening

To open a chat the `chatViewController` shall be received with notification of appearance parameters `THRAttrubutes`  
The received ViewController can be presented in any native manner:

<details open><summary>Swift</summary>

```swift
let attributes = THRAttributes()
let vc = Threads.threads().chatViewController(with: attributes)
navigationController?.pushViewController(vc, animated: true)
// ...
```
</details>

<details><summary>Objective-C</summary>

```objective-c
THRAttributes *attributes = [[THRAttributes alloc] init];
UIViewController *vc = [[Threads threads] chatViewControllerWithAttributes:attributes];
[self.navigationController pushViewController:vc animated:YES];
// ...
```
</details>

Native examples of chat presentation: [[Chat opening]]

## What’s next?
Then we recommend to familiarize with  [[Appearance and behavior setting]] и [[Additional features]], where you can learn how to activate logging, receive a number of unread messages, set a design using `THRAttributes` etc.  

