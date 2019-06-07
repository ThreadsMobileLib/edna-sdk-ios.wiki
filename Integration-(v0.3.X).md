### Differences in integration for version 0.3.X:

1. Method `didFinishLaunchingWithOptions`:

       [[PushServerAPI default] setOnPushMessagesReceived: ^(NSArray<PushNotificationMessage *> *messages) {
           for (PushNotificationMessage *message in messages) {
               THRMessageRecieveState state = [[Threads threads] didRecievePushMessage: message];
               if (state != THRMessageRecieveStateNotAccepted) {
                   NSLog(@"Push notification was accepted by chat framework");
               } else {
                   NSLog(@"Push notification wasn’t accepted by chat framework");
               }
           }
       }];

2. Next methods:
   * `didReceiveRemoteNotification:` of the interface `UIApplicationDelegate`
   * `didReceiveRemoteNotification:fetchCompletionHandler:` of the interface`UIApplicationDelegate`
   * `userNotificationCenter:willPresentNotification:` of the interface`UNUserNotificationCenterDelegate` if `UNUserNotificationCenter` used  
   
   Add code:  

         //if completionHandler is absent, just pass nil in the method below
         THRMessageRecieveState state = [Threads didReceiveShortPush: userInfo handler: completionHandler];
         if(state == THRMessageRecieveStateAccepted) {
             NSLog(@"Short Push accepted by chat");
         } else {
             NSLog(@"Short Push not accepted by chat");
         }

   Variable `state` can be of the following values after the call of the method `[[Threads threads] didRecievePushMessage: message]`:
   * `THRMessageRecieveStateAccepted` - push-notification received by the chat
   * `THRMessageRecieveStateAlreadyExist` - пpush-notification (duplicate) received by the chat
   * `THRMessageRecieveStateNotAccepted` - push-notification not received by the chat, in this case you need to add processing of the notification in the app