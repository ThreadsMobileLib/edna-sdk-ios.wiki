# Threads

- [Свойства](#user-content-Свойства)
	- [Конфигурация](#user-content-Конфигурация)
	- [Клиент](#user-content-Клиент)
	- [Состояние](#user-content-Состояние)
- [Методы](#user-content-Методы)
	- [Интеграция](#user-content-Интеграция)
	- [Инструменты](#user-content-Инструменты)
	- [Программная отправка сообщений](#user-content-Программная-отправка-сообщений)


## Свойства

### Конфигурация

- `MFMSPushLite *mfmsPush` - Доступ к экземпляру MFMSPushLite
- `id <ThreadsDelegate> delegate` - Делегат Threads. Обычно AppDelegate.
- `BOOL isProductionMFMSServer` - Переключение между продуктовым и тестовым MFMS сервером. По-умолчанию: `NO`.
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
- `NSString *clientSignature` - Подпись авторизации `CLIENT_ID`. Подпись должна быть сгенерирована на вашем сервере на основе `CLIENT_ID` с использованием закрытого ключа RSA, затем зашифрована в Base64.
- `NSString *data` - Json строка, c кастомными параметрами пользователя. Параметры которые будут отображены в общей информации о клиенте: `name`, `phone`, `email`. Устанавливается одноувроневым словарем `data` в методе `Threads setClientWithId: ... data:(NSDictionary * _Nullable)data`. Пример:

  ``` 

    [[Threads threads] setClientWithId:clientId
                                  name:clientName
                                  data:@{
                                      @"name":@"Name Surname",
                                      @"phone":@"+7-999-999-99-99",
                                      @"email":@"e@mail.com",
                                      @"customField":@"customValue"
                                  }
                             appMarker:clientAppMarker
                             signature:clientSignature];

  ```
  

### Состояние

- `BOOL isClientSet` - Указан ли в чате клиент.
- `NSInteger unreadMessagesCount` - Количество непрочитанных сообщений.

## Методы

### Интеграция

* `- (void)configurePushTransportProtocolWithDelegate:(id<ThreadsDelegate> _Nullable)delegate productionMFMSServer:(BOOL)productionMFMSServer historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL` - стартовая конфигурация `Threads` c пуш-транспортным протоколом, необходимо вызывать в AppDelegate. Параметры:
  * `delegate` - Делегат Threads. Обычно AppDelagte
  * `productionMFMSServer` - Переключение между продуктовым и тектовым MFMS сервером
  * `historyURL` - URL загрузки истории
  * `fileUploadingURL` - URL загрузки файлов

* `- (void)configureThreadsGateTransportProtocolWithDelegate:(id<ThreadsDelegate> _Nullable)delegate webSocketURL:(NSURL *)webSocketURL providerUid:(NSString *)providerUid historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL` - стартовая конфигурация `Threads` с веб-сокет транспортным протоколом, необходимо вызывать в AppDelegate. Параметры:
  * `delegate` - Делегат Threads. Обычно AppDelagte. 
  * `webSocketURL` - URL подключения к сокету
  * `providerUid` - идентификатор приложения
  * `historyURL` - URL загрузки истории
  * `fileUploadingURL` - URL загрузки файлов

* `- (void)configureWithDelegate:(id<ThreadsDelegate> _Nullable)delegate productionMFMSServer:(BOOL)productionMFMSServer historyURL:(NSURL *)historyURL fileUploadingURL:(NSURL *)fileUploadingURL` - 

* `- (void)registerApplicationForRemoteNotificationsStandartOptionsWithAuthorizationStatusDenied:(void (^)(void))authorizationStatusDenied completionHandler:(THRRemoteNotificationsRegistrationCompletion _Nonnull)completionHandler` - Регистрация приложения на APNS сервере. Параметры:
  * `authorizationStatusDenied` - Блок обработки отказа пользователя от приема PUSH уведомлений.
  * `completionHandler` - Блок замершения регистрации приложения на APNS сервере.

#### Методы регистрации и обработки нотификаций

Методы регистрации и обработки нотификаций, должны быть вызваны только в соответсвующих методах AppDelegate.

```objective-c
- (void)applicationDidRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings;
- (void)applicationDidRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken;
- (void)applicationDidFailToRegisterForRemoteNotificationsWithError:(NSError *)error;
- (void)applicationDidReceiveRemoteNotification:(NSDictionary *)userInfo;
- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions options))completionHandler
- (void)applicationDidReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(THRMessageRecieveState state))completionHandler;
```

#### Работа с клиентом

* `- (void)setClientWithId:(NSString *)id name:(NSString * _Nullable)name appMarker:(NSString * _Nullable)appMarker signature:(NSString *)signature;` - Установка клиента. 
  * `id` - уникальный идентификатор клиента, обязательный параметр. 
  * `name` - имя пользователя, опциональный параметр. 
  * `appMarker` - идентификатор чата, опциональный параметр. Необходимо использовать только для [[Мультичат]]. В качестве APP_MARKER может быть любая уникальная строка. APP_MARKER должен быть одинаковым у соответствующих Android и iOS приложений.
  * `signature` - авторизационная подпись clientId, на данный момент опциональный параметр, проверка включается на сервере Threads. Подпись должна генерироваться на вашем сервере авторизации на основе clientId с помощью приватного ключа RSA, затем зашифрована в Base64. По общей схеме работы с подписью см. документацию по бэкенду

* `(void) logout` - Разлогинить текущего клиента - приложение перестанет получать сообщения для этого клиента. **Важно**: При смене clientId автоматического логаута не производится.
* `(void) logout: (NSString*) clientId` - Разлогинить клиента с конкретным идентификатором

#### Создание экрана чата

* `- (UIViewController *)chatViewControllerWithAttributes:(THRAttributes *)attributes` - создание `viewController` чата, с заданными атрибутами
* `- (UIViewController *)chatViewControllerWithAttributes:(THRAttributes *)attributes completionHandler:(THROperationCompletion _Nullable)completionHandler` - создание `viewController` чата, с заданными атрибутами и обработчиком успешности инициализации чата

### Инструменты

* `(NSString *) version` - Возвращает версию библиотеки Threads
* `- (void) clearCachedFiles` - Очистить локальный кэш картинок
* `- (BOOL) isThreadsOriginPushUserInfo:(NSDictionary *)userInfo` - Проверка, принадлежит ли Push уведомление `Threads`.
* `- (NSString *) getAppMarkerFromPushUserInfo:(NSDictionary *)userInfo` - Извлечь `APP_MARKER` из Push уведомления

### Программная отправка сообщений

Подробнее смотри: [[Программная отправка сообщений]]
typedef void(^THROperationCompletion)(NSError * _Nullable error);
* `- (void)sendMessageWithText:(NSString *)text completion:(nullable THROperationCompletion)completion` - Отправка текстового сообщения
* `- (void)sendMessageWithImage:(UIImage *)image completion:(nullable THROperationCompletion)completion` - Отправка изображения