## Dependencies:

`MFMSPushLite` is provided along with the Threads library.

Dependencies in CocoaPods:
```
# Uncomment the next line to define a global platform for your project
# platform :ios, '8.0'

target 'Your Project Name' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  pod 'ReactiveObjC'
end

```

## Connection via CocoaPods:
Threads can be connected via CocoaPods
```
pod 'Threads'
```
The `universal` distr is provided in CocoaPods , which means that you need to remove extra pieces of architecture to publish in AppStore, use sh-script for that, added in `BuildPhases` after the step `Embed frameworks`:
```
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

# This script loops through the frameworks embedded in the application and
# removes unused architectures.
find "$APP_PATH" -name '*.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
    echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    echo "Merging extracted architectures: ${ARCHS}"
    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    echo "Replacing original executable with thinned version"
    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```

## Linking the library MFMSPushLite

The framework Threads-iOS is based on the library MFMSPushLite responsible for the reception of push notifications. To launch a chat first of all you need to configure the work of push notifications in accordance with the documentation on MFMSPushLite configuration.  

### MFMSPushLite configuration

You need to create and pass to your deployment manager developer/production push-certificate (s) in the format `.p12` and their passwords .  
Full description of push-library: [MFMSPushLite.pdf](https://github.com/ThreadsMobileLib/threads-sdk-ios-releases/blob/master/MFMSPushLite.pdf)  

## Configuration of push-notifications 

In order to prevent the conflict between chat push-notification and push-notifications of the main application, the code of notification processing was moved to the external access zone. To configure the reception of chat push-notifications you must:

1. Import header files `<MFMSPushLite/MFMSPushLite.h>` and `<Threads/Threads.h>` into AppDelegate
1. Add `@property MFMSPushLite* pushAPI;`
1. Add the following code to the method `didFinishLaunchingWithOptions:`:

       if (@available(iOS 10, *)) {
           UNUserNotificationCenter *center = [UNUserNotificationCenter currentNotificationCenter];
           center.delegate = self;
           [center requestAuthorizationWithOptions:(UNAuthorizationOptionSound | UNAuthorizationOptionAlert | UNAuthorizationOptionBadge) completionHandler:^(BOOL granted, NSError * _Nullable error){
               if(!error){
                   dispatch_async(dispatch_get_main_queue(), ^{
                       [[UIApplication sharedApplication] registerForRemoteNotifications];
                   });
               }
           }];
       } else {
           [[UIApplication sharedApplication] registerForRemoteNotifications];
       }

       self.pushAPI = [[MFMSPushLite alloc] initWithDelegate:self];
       self.pushAPI.autoRegisterForNotification = false;
       [self.pushAPI start];

1. Implement interface  `AppDelegate () <MFMSPushLiteDelegate>`:

       - (BOOL)isProductionWithPushApi:(MFMSPushLite * _Nonnull)pushApi {
           //Return true if build must work with production mfmfs server, false for test environment
           return [AppDelegate isProduction];
       }
        - (id<PushServerApiConfigDataSource>)configWithPushApi:(MFMSPushLite *)pushApi {
           PushServerApiConfig* config = [PushServerApiConfig new];
           return config;
       }
        -(void)onPushMessagesReceivedWithPushApi:(MFMSPushLite *)PushApi messages:(NSArray<PushNotificationMessage *> *)messages{
           for(PushNotificationMessage *message in messages) {
               THRMessageRecieveState state = [Threads didReceiveFullPush: message];
               if(state == THRMessageRecieveStateAccepted) {
                   NSLog(@"Full Push accepted by chat");
               } else {
                   NSLog(@"Full Push not accepted by chat");
               }
           }
       }
        -(void)onErrorWithPushApi:(MFMSPushLite *)PushApi error:(NSString *)error{
           NSLog(@"MFMSPushLite Error: %@", error);
       }

1. Add the corresponding calls of `pushAPI` into the registration methods:

        - (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
            [self.pushAPI.appDelegate didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
        }

        - (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings {
            [self.pushAPI.appDelegate didRegisterUserNotificationSettings:notificationSettings];
        }

        - (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error{
            [self.pushAPI.appDelegate didFailToRegisterForRemoteNotificationsWithError:error];
        }

4. Add the code of message processing into the following methods: 

   * `didReceiveRemoteNotification:` of the interface `UIApplicationDelegate`  

   Add the code of notification processing:  

        [self.pushAPI.appDelegate didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];

        //если completionHandler отсутствует, достаточно передать nil в методе ниже
        THRMessageRecieveState state = [Threads didReceiveShortPush: userInfo handler: completionHandler];
        if(state == THRMessageRecieveStateAccepted) {
            NSLog(@"Short Push accepted by chat");
        } else {
            NSLog(@"Short Push not accepted by chat");
        }

   * `didReceiveRemoteNotification:fetchCompletionHandler:` of the interface`UIApplicationDelegate`
   * `userNotificationCenter:willPresentNotification` of the interface`UNUserNotificationCenterDelegate`, if `UNUserNotificationCenter` is used  

   Add the code of notification processing: 

        dispatch_group_t dispatchGroup = dispatch_group_create();
    
        dispatch_group_enter(dispatchGroup);
        [self.pushAPI.appDelegate didReceiveRemoteNotification: userInfo fetchCompletionHandler: ^(UIBackgroundFetchResult result) {
            dispatch_group_leave(dispatchGroup);
        }];
    
        dispatch_group_enter(dispatchGroup);
        THRMessageRecieveState state = [Threads didReceiveShortPush: userInfo handler: ^(UIBackgroundFetchResult result) {
            dispatch_group_leave(dispatchGroup);
        }];
    
        dispatch_group_notify(dispatchGroup, dispatch_get_main_queue(), ^{
            if(state == THRMessageRecieveStateAccepted) {
                NSLog(@"Short Push accepted by chat");
            } else {
                NSLog(@"Short Push not accepted by chat");
            }
            completionHandler(UIBackgroundFetchResultNewData);
        });


   The call of `[[Threads threads] didRecievePushMessage: message]` returns `state` which can have the following values:
   * `THRMessageRecieveStateAccepted` – push-notification received by chat
   * `THRMessageRecieveStateNotAccepted` - push-notification not received by chat; in this case, add the notification processing in the application

## Threads configuration

Basic settings: 
* `PS_FILE_UPLOAD_URL` - URL of file uploads, ask your deployment manager.  
* `PS_HISTORY_URL` - URL of chat history uploads, ask your deployment manager.  
* `PS_CLIENTID_IS_ENCRYPTED` - whether `clientID` is encrypted  

You can specify settings in `Info.plist` or in code. Settings in code have higher priority then in plist.
   
	<key>PS_API_CONFIG</key>
	<dict>
		<key>PS_FILE_UPLOAD_URL</key>
		<string>YOUR_DATASTORE_URL</string>
		<key>PS_HISTORY_URL</key>
		<string>YOUR_HISTORY_URL</string>
		<key>PS_CLIENTID_IS_ENCRYPTED</key><false/>
	</dict>
* `+ (void) setFileUploadUrl: (NSString*) fileUploadUrl;`
* `+ (void) setHistoryUrl: (NSString*) historyUrl;`
* `+ (void) setClienIdEncrypted: (BOOL) isEncrypted;`

User settings:
* `[Threads setClientId:(NSString*) clientId]` - unique client identifier, mandatory
* `[Threads setClientIdSignature: (NSString*) clientIdSignature]` - authorized signature of clientId, must be generated on your server based on clientId using private key RSA, then encrypted in Base64. See backend manuals for general scheme of signature workflow   
* `[Threads setClientName:(NSString*) clientName]` - user name, optional.
* `[Threads setData: (NSString) data]` - custom data, see [[Threads-API]].

Appearance:
* `[Threads setAttributes: (THRAttributes*) attributes]` - appearance settings, by default: `[THRAttributes defaultAttributes]`, see [[Behavior and appearance]].

## User registration

Так как попытка зарегистрировать устройство на push-сервисе удается не с первого раза, проще всего написать отдельную функцию регистрации. Состояние регистрации вернется в переменной state в completion-блоке, исходя из которой можно либо открыть окно чата если `state = YES`, либо попытаться зарегистрировать пользователя еще раз при `state = NO`:

    - (void) registerAndShow {
        [Threads registerClientWithCompletion:^(BOOL state) {
            if (state)
                [Threads show];
            else
                [self registerAndShow];
        }];
    }

Остановка получения пушей - для того чтобы перестать получать пуши для текущего `clientId` - нужно вызвать метод `[Threads logout]`.

*Внимание:* Данные методы необходимо выполнять в том числе и тогда, когда происходит перелогин с одного аккаунта на другой в основном приложении

Вы можете показать чат в вашем приложении несколькими способами:

* `[Threads show]` - открывает чат в отдельном окне поверх вашего приложения

* `[Threads showInView:(UIView *)view parentController:(UIViewController *)parentController bottomSpacing:(CGFloat)spacing`  - добавляет чат как дочерний контроллер на указанный `parentController` в указанный `view` (контейнер), `spacing` - высота tabBar-а приложения (для корректной работы библиотеки в самописных tabController-ах).


## Получение истории сообщений из настраиваемого источника

В библиотеке есть возможность получить историю сообщений из любого источника, умеющего возвращать массив сообщений в специальном формате. Для настройки источника необходимо в файле `Info.plist` основного приложения внутри словаря `PS_API_CONFIG` создать текстовое поле `PS_HISTORY_URL`

Пример правильной иерархии:

    <key>PS_API_CONFIG</key>
    	<dict>
                ...
    		<key>PS_HISTORY_URL</key>
    		<string>YOUR_HISTORY_URL</string>
    		...
	</dict>

Значением поля `PS_HISTORY_URL` должна быть валидная ссылка на датастор.

*Внимание:* Сылка должна заканчиваться символом `/` и не должна заказчиваться на `history`.

### Пользовательские HTTP-заголовки

Настраиваемый источник истории сообщений может потребовать отправку дополнительных HTTP-заголовков. Для этого необходимо задать соответствующий атрибут под названием `customHTTPHeadersForDataStore`.

Это объект класса `NSDictionary`, где ключами и значениями выступают `NSString`. Чтобы задать пользовательские HTTP-заголовки, достаточно проинициализировать переменную `customHTTPHeadersForDataStore`:

    attrs.customHTTPHeadersForDataStore =
      @{@"http_header_key_1" : @"http_header_value_1",
      @"http_header_key_2" : @"http_header_value_2"};


### Подключение нескольких приложений к одному серверу

Threads поддерживает подключение нескольких приложений к одному серверу. Для этого нужно настроить идентификатор `appMarker` на сервере и в приложениях.
В iOS приложении: 
```
[Threads setAppMarker:  appMarker]
```
В качестве `appMarker` может быть любая уникальная строка. `appMarker` должен быть одинаковым у соответствующих Android и iOS приложений.

### Интеграции нескольких чатов в одном приложении:
Для реализации мультичата нужно задавать `clientId` и `appMarker` перед открытием соответсвующего чата
Например для запуска чата 1:
```
[Threads setClientId: clientId1];
[Threads setAppMarker:  appMarker1];
```
Для запуска чата 2:
```
[Threads setClientId: clientId2];
[Threads setAppMarker:  appMarker2];
```
`THRAttributes` могут быть одинаковые, могут быть различные  
**Важно:** `clientId1` и `clientid2` должны быть различными. На данный момент из коробки не поддерживается мультичат с одним и тем же `clientId`. Но реализация мультичата с одним клиентом при этом возможна - для этого свяжитесь с вашим менеджером подключения.  