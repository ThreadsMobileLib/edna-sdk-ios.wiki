### Отличия в интеграции для версий 0.3.X:

1. В методе `didFinishLaunchingWithOptions`:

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

2. В следующие методы:
   * `didReceiveRemoteNotification:` интерфейса `UIApplicationDelegate`
   * `didReceiveRemoteNotification:fetchCompletionHandler:` интерфейса `UIApplicationDelegate`
   * `userNotificationCenter:willPresentNotification:` интерфейса `UNUserNotificationCenterDelegate` если используется `UNUserNotificationCenter`  
   
   Добавьте код:  

         //если completionHandler отсутствует, достаточно передать nil в методе ниже
         THRMessageRecieveState state = [Threads didReceiveShortPush: userInfo handler: completionHandler];
         if(state == THRMessageRecieveStateAccepted) {
             NSLog(@"Short Push accepted by chat");
         } else {
             NSLog(@"Short Push not accepted by chat");
         }

   В переменной `state` после вызова метода `[[Threads threads] didRecievePushMessage: message]` может быть записано одно из трех значений:
   * `THRMessageRecieveStateAccepted` - пуш-уведомление принято чатом
   * `THRMessageRecieveStateAlreadyExist` - пуш-уведомление (дубликат) принято чатом
   * `THRMessageRecieveStateNotAccepted` - пуш-уведомление не принято чатом, в этом случае необходимо добавить обработку пуша в приложение