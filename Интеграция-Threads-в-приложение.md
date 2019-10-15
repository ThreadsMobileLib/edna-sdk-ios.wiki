Инструкция по подключению библиотеки Threads в приложение. Примеры предоставлена на `Objective-C` и `Swift`

- [Зависимости](#Зависимости)
- [Подключение через Cocoapods](#подключение-через-Cocoapods)
- [Ручное подключение](ручное-подключение)
- [Импорт Threads](#импорт-threads)
- [Конфигурация](#конфигурация)
- [Реализация метода конфигурации](#реализация-метода-конфигурации)
- [Реализация метода регистрации для приема PUSH уведомлений](#реализация-метода-регистрации-для-приема-push-уведомлений)
- [Реализация методов протокола ThreadsDelegate](#реализация-методов-протокола-threadsdelegate)

## Зависимости

Для корректной работы Threads, необходимо подключить библиотеку `MFMSPushLite`.

- `MFMSPushLite` предоставляется вместе с библиотекой Threads.

## Подключение через Cocoapods

Threads можно подключить через CocoaPods:

```ruby
pod 'Threads'
```

## Ручное подключение

Библиотека доступна для прямого скачивания. `Threads.fraework` можете загрузить из раздела "Релизы"

- [Релизы Threads](https://github.com/ThreadsMobileLib/threads-sdk-ios-releases/releases)

После загрузки последней версии перенесите `Threads.fraework` в проект и подключите в `Embeded Binaries`.

## Очистка архитектур*

Threads поставляется как `universal` сборка (Для возможности запуска на симуляторе), а значит для публикации в AppStore нужно убрать излишние архитектуры, для этого можно использовать sh-скрипт, добавленный в `BuildPhases` после шага `Embed frameworks`:

```bash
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
\* Актуально только для ручной интеграции. Cocoapods очищает самостоятельно.


## Импорт Threads

Импортируйте фреймворк в `AppDelegate`:

**Swift**:

```swift
import Threads
```

<details><summary> **Objective-C** </summary>

```objective-c
#import <Threads/Threads.h>
```

</details>

## Конфигурация

В методе `application:didFinishLaunchingWithOptions:` сконфигурируйте Threads и зарегистрируйте устройство для приема PUSH уведомлений.

**Swift**:

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    
    // Step 1: Configure Threads Framework
    configureThreads()
    
    // Step 2: Register device for remote notifications
    registerForRemoteNotifications()
        
    return true
}
```

<details><summary>**Objective-C**</summary>

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    // Step 1: Configure Threads Framework
    [self configureThreads];
    
    // Step 2: Register device for remote notifications
    [self registerForRemoteNotifications];
        
    return YES;
}
```

</details>

## Реализация метода конфигурации

**Swift**:

```swift
func configureThreads() {
    let threads = Threads.threads()
    threads.isDebugLoggingEnabled = true
    
    threads.configure(
        with: self,
        productionMFMSServer: true,
        historyURL: URL(string: <#HISTORY_URL#>)!,
        fileUploadingURL: URL(string: <#FILE_UPLOADING_URL#>)!
    )
}
```

<details><summary>**Objective-C**</summary>

```objective-c
- (void)configureThreads {
    Threads *threads = [Threads threads];
    threads.isDebugLoggingEnabled = YES;
    
    [threads configureWithDelegate:self
              productionMFMSServer:YES
                        historyURL:<#HISTORY_URL#>
                  fileUploadingURL:<#FILE_UPLOADING_URL#>];
}
```

</details>

## Реализация метода регистрации для приема PUSH уведомлений

**Swift**:

```swift
func registerForRemoteNotifications() {
    if #available(iOS 10.0, *) {
        UNUserNotificationCenter.current().delegate = self
    }
    Threads.threads().registerApplicationForRemoteNotificationsStandartOptions(authorizationStatusDenied: {
        // Handle deny notifications
    }) { deviceToken in
        // Handle received device token if needed
    }
}
```

<details><summary>**Objective-C**</summary>

```objective-c
- (void)registerForRemoteNotifications {
    if (@available(iOS 10, *)) {
        [UNUserNotificationCenter currentNotificationCenter].delegate = self;
    }
    [[Threads threads] registerApplicationForRemoteNotificationsStandartOptionsWithAuthorizationStatusDenied:^{
        NSLog(@"Remote notifications denied");
    } completionHandler:^(NSData * _Nullable deviceToken) {
        NSLog(@"Application registered for remote notifications %@", deviceToken);
    }];
}
```

</details>

Далее необходимо реализовать системные методы делигата для работы с push уведомлениями

**Swift:**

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

<details><summary>**Objective-C**</summary>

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

## Реализация методов протокола ThreadsDelegate

В завершении необходимо реализовать методы протокола `ThreadsDelegate`

Подробнее о методах протокола `ThreadsDelegate` см [документацию по API](Threads.md).

**Swift**:

```swift
func threads(_ threads: Threads, unreadMessagesCount: UInt) {
	// handle messages count update
}
    
func threads(_ threads: Threads, didReceiveError error: Error) {
    print("Threads received error = \(error.localizedDescription)")
}

```

<details><summary>**Objective-C**</summary>

```objective-c
- (void)threads:(Threads *)threads unreadMessagesCount:(NSUInteger)unreadMessagesCount {
    // handle messages count update
}

- (void)threads:(Threads *)threads didReceiveError:(NSError *)error {
    NSLog(@"Threads received error = %@", error.localizedDescription);
}
```

</details>

## Смотри также 

### Интеграция в проект

1. [Интеграция](Integration.md)
2. [Регистраиця клиента](Client.md)
3. [Открытие чата](Presentation.md)

### Дополнительный материал

- [Настройка дизайна](Design.md)
- [Настройка поведения](Behavivor.md)
- [Программная отправка сообщений](MessageSubmitting.md)
- [Интеграции нескольких чатов в одном приложении](Multichat.md)

### Threads Reference

- [Threads](Threads.md)
- [ThreadsDelegate](ThreadsDelegate.md)
