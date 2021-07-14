- [Properties](#user-content-Properties)
	- [Configuration](#user-content-Configuration)
	- [Client](#user-content-Client)
	- [State](#user-content-State)
- [Methods](#user-content-Methods)
	- [Integration](#user-content-Integration)
	- [Tools](#user-content-Tools)
	- [Software sending of messages](#user-content-Software-sending-of-messages)


## Properties

### Configuration

- `MFMSPushLite *mfmsPush` - Access to MFMSPushLite instance
- `id <ThreadsDelegate> delegate` - Delegate of Threads. Usually AppDelegate.
- `BOOL isProductionMFMSServer` - Switching between product and test MFMS server. By default: `NO`.
- `BOOL isClientIdEncrypted` - Flag specifying that `CLIENT_ID` is sent encrypted.
- `BOOL isAnalyticsEnabled` - Parameter for Google Analytics enabling/disabling.
- `BOOL isDebugLoggingEnabled` - Parameter for requests logging and library operation enabling..
- `BOOL isSocketAdditionalDebugLoggingEnabled` - Additional logging of socket connection. Applied only with ThreadsGateTransportProtocol
- `BOOL isShowsNetworkActivity` - Parameter for showing network activity in status bar.
- `NSInteger fileSizeLimit` - Uploaded file size limit in bytes.
- `THRAttributes *attributes` - Chat behavior and appearance settings. [Documentation](https://github.com/ThreadsMobileLib/edna-sdk-ios/wiki/Appearance-and-behavior-setting).
- `NSURL *historyURL` - URL of history uploading.
- `NSURL *fileUploadingURL` - URL of files uploading.

### Client

- `NSString *clientId` - Current installed `CLIENT_ID`.
- `NSString *clientName` - Current client name.
- `NSString *appMarker` - Application marker (used for connection of several applications to a single server or implementation of several chats under single application).
- `NSString *clientSignature` - `CLIENT_ID` authorization signature. The signature shall be generated on your server based on `CLIENT_ID` using private key RSA, and then encrypted in Base64.
- `NSString *data` - Json string, with custom parameters of a user. Parameters to be displayed in general information on client:  `name`, `phone`, `email`. Example:
  ``` 
  {
    "name": "Name Surname",
    "phone": "+7-999-999-99-99",
    "email": "e@mail.com",
    "customField":"customValue"
  }
  ```
  

### State

- `BOOL isClientSet` - whether a client is specified in a chat.
- `NSInteger unreadMessagesCount` - number of unread messages.

## Methods

### Integration

* `- (void)configurePushTransportProtocolWithDelegate:(id<ThreadsDelegate> _Nullable)delegate productionMFMSServer:(BOOL)productionMFMSServer historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL` - start configuration of `Threads` with push-transport protocol, shall be called in AppDelegate. Parameters:
  * `delegate` - Threads delegate. Usually AppDelagte
  * `productionMFMSServer` - Switching between product and test MFMS server
  * `historyURL` - URL of history uploading
  * `fileUploadingURL` - URL of files uploading

* `- (void)configureThreadsGateTransportProtocolWithDelegate:(id<ThreadsDelegate> _Nullable)delegate webSocketURL:(NSURL *)webSocketURL providerUid:(NSString *)providerUid historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL` - start configuration of  `Threads` with web-socket transport protocol, shall be called in AppDelegate. Parameters:
  * `delegate` - Threads delegate. Usually AppDelagte. 
  * `webSocketURL` - URL connections to socket
  * `providerUid` - application ID
  * `historyURL` - URL of history uploading
  * `fileUploadingURL` - URL of files uploading

* `- (void)configureWithDelegate:(id<ThreadsDelegate> _Nullable)delegate productionMFMSServer:(BOOL)productionMFMSServer historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL` - 

* `- (void)registerApplicationForRemoteNotificationsStandartOptionsWithAuthorizationStatusDenied:(void (^)(void))authorizationStatusDenied completionHandler:(THRRemoteNotificationsRegistrationCompletion _Nonnull)completionHandler` - Application registration on APNS server. Parameters:
  * `authorizationStatusDenied` - processing unit of user refusing from PUSH-notifications receiving.
  * `completionHandler` - unit of application registration completion on APNS server.

#### Notifications registration and processing methods

Notifications registration and processing methods shall be called only in the corresponding methods of AppDelegate.

```objective-c
- (void)applicationDidRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings;
- (void)applicationDidRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken;
- (void)applicationDidFailToRegisterForRemoteNotificationsWithError:(NSError *)error;
- (void)applicationDidReceiveRemoteNotification:(NSDictionary *)userInfo;
- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions options))completionHandler
- (void)applicationDidReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(THRMessageRecieveState state))completionHandler;
```

#### Operation with client

* `- (void)setClientWithId:(NSString *)id name:(NSString * _Nullable)name appMarker:(NSString * _Nullable)appMarker signature:(NSString *)signature;` - Client setting. 
  * `id` - unique client ID, mandatory parameter. 
  * `name` - user name, optional parameter. 
  * `appMarker` - chat ID, optional parameter. Required for use only for [[Multichat]]. Any unique string can act as APP_MARKER. APP_MARKER shall be the same for the corresponding Android and iOS applications.
  * `signature` - authorized signature of clientId, optional parameter currently, check is activated on Threads server. Signature shall be generated on your authorization server based on clientId using private key RSA, and then shall be encrypted in Base64. See back-end documentation for overview of operation with signature.

* `(void) logout` - Log-out of the current client – application stops receiving messages for that client. **Important**: at change of clientId the automatic log-out is not performed.
* `(void) logout: (NSString*) clientId` - log-out of client with a certain ID

#### Creation of chat screen

* `- (UIViewController *)chatViewControllerWithAttributes:(THRAttributes *)attributes` - создание `viewController` чата, с заданными атрибутами
* `- (UIViewController *)chatViewControllerWithAttributes:(THRAttributes *)attributes completionHandler:(THROperationCompletion _Nullable)completionHandler` - creation of `viewController` of chat, with specified attributes and chat initialization success processor

### Tools

* `(NSString *) version` - Returns version of Threads library
* `- (void) clearCachedFiles` - Clear local cache of images
* `- (BOOL) isThreadsOriginPushUserInfo:(NSDictionary *)userInfo` - Verification if Push-notification belongs to `Threads`.
* `- (NSString *) getAppMarkerFromPushUserInfo:(NSDictionary *)userInfo` - Extract `APP_MARKER` from Push-notification

### Software sending of messages

See details in: [[Программная отправка сообщений]]
typedef void(^THROperationCompletion)(NSError * _Nullable error);
* `- (void)sendMessageWithText:(NSString *)text completion:(nullable THROperationCompletion)completion` - Text message sending
* `- (void)sendMessageWithImage:(UIImage *)image completion:(nullable THROperationCompletion)completion` - Image sending