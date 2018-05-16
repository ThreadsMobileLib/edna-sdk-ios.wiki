## API класса Threads

* `@property NSString *clientId` - Identifier of client
* `@property NSString *clientName` - Name of client 
* `@property NSString *data` - Custom data;
* `@property BOOL analyticsEnabled` -  Boolean parameneter, which enable or disable Google Analytics 
* `@property BOOL debugLogggingEnabled` - Debug logging enabling paramter
* `@property NSString *helloTitle` - It is title that will be show in the empty screen of chat 
* `@property NSString *helloDescription` - It is description that will be show in the empty screen of chat 
* `@property (readonly) BOOL fragmented` - It is boolean which tell us about chat style: fragmented or not
* `@property (nonatomic, readonly) NSInteger unreadedMessagesCount` - Return count of unreaded messages
* `@property (strong, nonatomic) void (^unreadedMessagesCountChanged)(NSInteger unreadedCount)` - Unreaded messages block which will be called on changing `unreadedMessagesCount` value

* `(instancetype) threads` - * Returns Threads singletone
* `(void) setAttributes: (THRAttributes*) attributes` - @param attributes: set if you need customization
* `(THRAttributes *) getAttributes` - Return attributes of chat
* `(void) setClientId: (NSString *) clientId` -  Setting client id for identity user on MFMS servers. It can be a phone number. 
* `(void) setClientName: (NSString *) clientName` - Setting client name for showing user's name on MFMS servers. Может быть пустым для версий 0.3.3+
* `(void) setData: (NSString *) data` - Setting custom data to be sent in client_info system message
* `(void) setDebugLoggingEnabled: (BOOL) enabled` - Enables\disables debug logging, default = NO
* `(void) setHelloTitle: (NSString *) title` -  Setting hello title.
* `(void) setHelloDescription: (NSString *) description` - Setting hello description.
* `(NSString *) getLastClientId` - Return last known client id. Need for demo project
* `(NSString *) getLastClientName` - Return last known client name. Need for demo project
* `(void) registerClientWithCompletion: (THRRegistrationCompletion) completion` - Registering clients with clientId on MFMS's servers.

* `(void) show` - Show Threads window in fullscreen mode
* `(void) showAnimated: (BOOL) animated` - Show Threads window in fullscreen mode with\without open animation
* `(void) showInView: (UIView *) view parentController: (UIViewController *) parentController bottomSpacing: (CGFloat) spacing` - Show Threads as subview
* `(void) dismissFromCurrentView` - Dismiss Threads
* `(void) logout` - Logout current clientId
* `(void) logout: (NSString*) clientId` - Logout specific clientId

* `(void) clearCachedFiles` - Clearing local cache of images
* `(NSString *) version` - Return current version of Threads

* `(void) showToolbarAnimated:(BOOL)animated` - show toolbar when need (for example, after dragging side menu)
* `(void) hideToolbarAnimated:(BOOL)animated` - hide toolbar when need (for example, after dragging side menu)

* `(void) showKeyboard` - Показать клавиатуру
* `(void) hideKeyboard` - Спрятать клавиатуру

* `(void) setMessageInputInset:(CGFloat)inset animated:(BOOL)animated` - Set inset for messages collection

* `(THRMessageRecieveState) didReceiveShortPush: (NSDictionary *) dict handler: (thr_nullable THRShortPushHandler) handler` - Short push message receiver

* `(THRMessageRecieveState) didReceiveFullPush: (PushNotificationMessage *) message` - Full push message receiver

* `(BOOL) threadsIsVisible` - Return boolean value which tells about visibility of Threads
