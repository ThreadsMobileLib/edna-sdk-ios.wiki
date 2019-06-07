#### The methods of class Threads

* `(void) setAttributes: (THRAttributes*) attributes` - set the attributes of chat appearance and behavior
* `(THRAttributes *) getAttributes` - return the current attributes of chat appearance and behavior
* `(void) setClientId: (NSString *) clientId` -  set the client identifier
* `(void) setClientName: (NSString *) clientName` - set client’s name (can be empty for verions 0.3.3+)
* `(void) setData: (NSString *) data` - Json string to pass custom parameters. Parameters that can be displayed in the client section: `name`, `phone`, `email`. Example:  
    ``` 
    {
      "name": "Name Surname",
      "phone": "+7-999-999-99-99",
      "email": "e@mail.com",
      "customField":"customValue"
    }
    ```
* `(void) setAppMarker: (NSString *) appMarker` - set the application marker (used to connect several applications to one server and enable multichat)
* `(void) setDebugLoggingEnabled: (BOOL) enabled` - turn on/off debug-logging, by default switched off
* `(void) setHelloTitle: (NSString *) title` -  set the title of the welcome message (displayed when the message list is empty)
* `(void) setHelloDescription: (NSString *) description` - - set the text of the welcome message (displayed when the message list is empty)
* `(void) registerClientWithCompletion: (THRRegistrationCompletion) completion` - register the client on the push platform MFMS. The result of the registration will be saved in the `completion` (BOOL state) – success or failure, `NSError *error` will contain the error information in case of an error. Must be called before showing the chat (if registration is unsuccessful, the chat will not be working)
* `(void) show` - show the Threads chat full screen. To turn on/off the animation use the variable `THRAttributes.shouldAnimateShowNavigation`
* `(void) showAnimated: (BOOL) animated` - show the Threads chat full screen without/with animation
* `(void) showInView: (UIView *) view parentController: (UIViewController *) parentController bottomSpacing: (CGFloat) spacing` - show the Threads chat inside the view. `bottomSpacing` defines the screen bottom margin (e.g. when using the tabs in the parent application)
* `(void) dismissFromCurrentView` - hide the Threads chat shown inside the view
* `(void) logout` - log out the current client – application will stop receiving messages from this client
* `(void) logout: (NSString*) clientId` - log out the client of a give client ID
* `(void) clearCachedFiles` - clear the local cache of images
* `(NSString *) version` - return the version of the Threads library

* `(void) showToolbarAnimated:(BOOL)animated` - show input toolbar (e.g. after hiding the side menu)
* `(void) hideToolbarAnimated:(BOOL)animated` - hide input toolbar (e.g. after showing the side menu)

* `(void) showKeyboard` - show keypad
* `(void) hideKeyboard` - hide keypad

* `(void) setMessageInputInset:(CGFloat)inset animated:(BOOL)animated` - set the bottom margin (to show the chat in the view)

* `(THRMessageRecieveState) didReceiveShortPush: (NSDictionary *) dict handler: (thr_nullable THRShortPushHandler) handler` - the receiver of short push notifications – must be called upon receiving notifications from APNS. Returns `sTHRMessageRecieveState` - `THRMessageRecieveStateAccepted` if a message is recognized as the one belonging to the Threads library, `THRMessageRecieveStateNotAccepted` – a message is not recognized

* `(THRMessageRecieveState) didReceiveFullPush: (PushNotificationMessage *) message` - the receiver of full push notifications, must be called upon receiving messages from PushServerAPI in the method `setOnPushMessagesReceived`. Returns `sTHRMessageRecieveState` - `THRMessageRecieveStateAccepted` if a message is recognized as the one belonging to the Threads library, `THRMessageRecieveStateNotAccepted` – a message is not recognized 

* `(instancetype) threads` - return singleton Threads

#### Properties and methods of the object Threads
* `NSString *clientId` - current client identifier
* `NSString *clientName` - current client’s name
* `NSString *data` - current custom data
* `BOOL debugLogggingEnabled` - whether debug logging is switched on
* `NSString *helloTitle` - title of welcome message (displayed when the message list is empty)
* `NSString *helloDescription` - text of welcome message (displayed when the message list is empty)
* `BOOL fragmented` - whether chat is shown inside the view (YES) or full screen (NO)
* `NSInteger unreadedMessagesCount` - return the number of unread messages
* `void (^unreadedMessagesCountChanged)(NSInteger unreadedCount)` - block called when the number of unread message is changed  `unreadedMessagesCount` (set as [[Threads threads] setUnreadedMessagesCountChanged:^(NSInteger messagesCount) { ... }]`
* `- (BOOL) threadsIsVisible` - return YES if a chat is displayed on the screen