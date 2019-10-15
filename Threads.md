# Threads

- [Свойства](#свойства)
	- [Конфигурация](#конфигурация)
	- [Клиент](#клиент)
	- [Состояние](#cостояние)
- [Методы](#методы)
	- [Интеграция](#интеграция)
	- [Переадресация данных методов делегата в Threads](#переадресация-данных-методов-делегата-в-threads)
	- [Работа с клиентом](#работа-с-клиентом)
	- [Инстантинирование экрана чата](#инстантинирование-экрана-чата)
	- [Инструменты](#инструменты)
	- [Программная отправка сообщений](#программная-отправка-сообщений)


## Свойства

### Конфигурация

- `MFMSPushLite *mfmsPush` - Доступ к экземпляру MFMSPushLite
- `id <ThreadsDelegate> delegate` - Делегат Threads. Обычно AppDelagte. Смотри [документацию по интеграции](Integration.md).
- `BOOL isProductionMFMSServer` - Переключение между продуктовым и тектовым MFMS сервером. По-умолчанию: `NO`.
- `BOOL isClientIdEncrypted` - Флаг указывающий что `CLIENT_ID` передается в зашифрованном виде.
- `BOOL isAnalyticsEnabled` - Параметер для включения/выключения Google Analytics.
- `BOOL isDebugLoggingEnabled` - Параметр для включения логирования запросов и работы библиотеки.
- `BOOL isShowsNetworkActivity` - Параметр для показа сетевой активности в статус-баре.
- `NSInteger fileSizeLimit` - Ограничение на размер загружаемого файла в байтах.
- `THRAttributes *attributes` - Настройки поведения и отображения чата. [Документация](https://github.com/ThreadsMobileLib/threads-sdk-ios-releases/wiki/Настройки-поведения-и-внешнего-вида).
- `NSURL *historyURL` - URL загрузки истории.
- `NSURL *fileUploadingURL` - URL загрузки файлов.

### Клиент

- `NSString *clientId` - Текущий установленный `CLIENT_ID`.
- `NSString *clientName` - Имя текущего клиента.
- `NSString *appMarker` - Маркер приложения (используется для подключения нескольких приложений к одному серверу или реализации нескольких чатов в одном приложении).
- `NSString *clientSignature` - Подпись авторизации `CLIENT_ID`. Подпись должна быть сгенерирована на вашем сервере на основе `CLIENT_ID` с использованием закрытого ключа RSA, затем шифруется в Base64.
- `NSString *data` - Json строка, в которой можно передать кастомные параметры пользователя. Параметры которые будут отображены в общей информации о клиенте: `name`, `phone`, `email`. Пример:  

``` 
{
  "name": "Name Surname",
  "phone": "+7-999-999-99-99",
  "email": "e@mail.com",
  "customField":"customValue"
}
```

### Состояние

- `BOOL isClientSet` - Указан ли в чате клиент.
- `NSInteger unreadMessagesCount` - Количество непрочитанных сообщений.

## Методы

### Интеграция

Первоначальный метод конфигурации `Threads`.

```objective-c
- (void)configureWithDelegate:(id<ThreadsDelegate> _Nullable)delegate productionMFMSServer:(BOOL)productionMFMSServer historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL
```

Входные параметры:

- `delegate` - Делегат Threads. Обычно AppDelagte. Смотри [документацию по интеграции](Integration.md).
- `productionMFMSServer` - Переключение между продуктовым и тектовым MFMS сервером.
- `historyURL` - URL загрузки истории.
- `fileUploadingURL` - URL загрузки файлов.

-

Регистрация приложения на APNS сервере.

```objective-c
- (void)registerApplicationForRemoteNotificationsStandartOptionsWithAuthorizationStatusDenied:(void (^)(void))authorizationStatusDenied completionHandler:(THRRemoteNotificationsRegistrationCompletion _Nonnull)completionHandler;
```

Входные параметры:

- `authorizationStatusDenied` - Блок обработки отказа пользователя от приема PUSH уведомлений.
- `completionHandler` - Блок замершения регистрации приложения на APNS сервере.

### Переадресация данных методов делегата в Threads

Следующие методы должны быть вызваны только в соответсвующих методах AppDelegate.

```objective-c
- (void)applicationDidRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings;
- (void)applicationDidRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken;
- (void)applicationDidFailToRegisterForRemoteNotificationsWithError:(NSError *)error;
- (void)applicationDidReceiveRemoteNotification:(NSDictionary *)userInfo;
- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions options))completionHandler
- (void)applicationDidReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(THRMessageRecieveState state))completionHandler;
```

### Работа с клиентом

Установка клиента

```objective-c
- (void)setClientWithId:(NSString *)id name:(NSString * _Nullable)name appMarker:(NSString * _Nullable)appMarker signature:(NSString *)signature;
```

Логаут клинета:

```objective-c
- (void)logout;
- (void)logoutWithClientId:(NSString *)clientId;
```

Подробнее смпотри документацию по [работе с клиентом](Client.md)

### Инстантинирование экрана чата

```objective-c
- (UIViewController *)chatViewControllerWithAttributes:(THRAttributes *)attributes;
- (UIViewController *)chatViewControllerWithAttributes:(THRAttributes *)attributes completionHandler:(THROperationCompletion _Nullable)completionHandler;
```

### Инструменты

Получение версии библиотеки.

```objective-c
- (NSString *)version;
```

Удаление кэшированных данных

```objective-c
- (void)clearCachedFiles;
```

Проверка, принадлежит ли Push уведомление `Threads`.

```objective-c
- (BOOL)isThreadsOriginPushUserInfo:(NSDictionary *)userInfo
```

Извлечь `APP_MARKER` из Push уведомления

```objective-c
- (NSString *)getAppMarkerFromPushUserInfo:(NSDictionary *)userInfo;
```

### Программная отправка сообщений

Подробнее смотри [документацию по программной отправке сообщений](MessageSubmitting.md).

Отправка текстового сообщения

```objective-c
- (void)sendMessageWithText:(NSString *)text completion:(nullable THROperationCompletion)completion;
```

Отправка изображения

```objective-c
- (void)sendMessageWithImage:(UIImage *)image completion:(nullable THROperationCompletion)completion;
```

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