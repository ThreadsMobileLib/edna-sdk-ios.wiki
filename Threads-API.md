#### Методы класса Threads

* `(void) setAttributes: (THRAttributes*) attributes` - Устанавливает атрибуты отображения и поведения чата
* `(THRAttributes *) getAttributes` - Возвращает текущие атрибуты отображения и поведения чата
* `(void) setClientId: (NSString *) clientId` -  Устанавливает идентификатор клиента
* `(void) setClientName: (NSString *) clientName` - Устанавливает имя клиента. Может быть пустым для версий 0.3.3+
* `(void) setData: (NSString *) data` - Json строка, в которой можно передать кастомные параметры пользователя. Параметры которые будут отображены в общей информации о клиенте: `name`, `phone`, `email`. Пример:  
    ``` 
    {
      "name": "Name Surname",
      "phone": "+7-999-999-99-99",
      "email": "e@mail.com",
      "customField":"customValue"
    }
    ```
* `(void) setAppMarker: (NSString *) appMarker` - Устанавливает маркер приложения (используется для подключения нескольких приложений к одному серверу или реализации нескольких чатов в одном приложении)
* `(void) setDebugLoggingEnabled: (BOOL) enabled` - Включение\выключение дебаг логирования, по-умолчанию - выключено
* `(void) setHelloTitle: (NSString *) title` -  Установливает заголовок приветствия (показывается при пустом списке сообщений)
* `(void) setHelloDescription: (NSString *) description` - Установливает текст приветствия (показывается при пустом списке сообщений)
* `(void) registerClientWithCompletion: (THRRegistrationCompletion) completion` - Регистрирует клиента на пуш-платформе MFMS. В completion будут переданы `BOOL state` - успешна ли регистрация, и `NSError *error` - в случае возникновения ошибок. Необходимо вызывать до показа чата - если регистрация не прошла - чат работать не будет.

* `(void) show` - Показать чат Threads на полный экран. Включение\выключение анимации устанавливается параметром `THRAttributes.shouldAnimateShowNavigation`
* `(void) showAnimated: (BOOL) animated` - Показать чат Threads на полный экран с/без анимации
* `(void) showInView: (UIView *) view parentController: (UIViewController *) parentController bottomSpacing: (CGFloat) spacing` - Показать чат Threads внутри вью. `bottomSpacing` определяет отсуп снизу экрана (например при использовании табов в родительском приложении)
* `(void) dismissFromCurrentView` - Скрыть чат Threads, показанный внутри вью.
* `(void) logout` - Разлогинить текущего клиента - приложение перестанет получать сообщения для этого клиента.
* `(void) logout: (NSString*) clientId` - Разлогинить клиента с конкретным идентификатором

* `(void) clearCachedFiles` - Очистить локальный кэш картинок
* `(NSString *) version` - Возвращает версию библиотеки Threads

* `(void) showToolbarAnimated:(BOOL)animated` - Показать тулбар ввода (например после скрытия бокового меню)
* `(void) hideToolbarAnimated:(BOOL)animated` - Спрятать тулабр ввода (например после открытия бокового меню)

* `(void) showKeyboard` - Показать клавиатуру
* `(void) hideKeyboard` - Спрятать клавиатуру

* `(void) setMessageInputInset:(CGFloat)inset animated:(BOOL)animated` - Установить отсуп снизу экрана (для показа чата во вью)

* `(THRMessageRecieveState) didReceiveShortPush: (NSDictionary *) dict handler: (thr_nullable THRShortPushHandler) handler` - Получатель коротких пуш-сообщений - необходимо вызывать в при получении пушей от APNS. Возвращает `THRMessageRecieveState` - `THRMessageRecieveStateAccepted` - если сообщение распознано как принадлежащее библиотеке Threads, `THRMessageRecieveStateNotAccepted` - если сообщение не распознано.

* `(THRMessageRecieveState) didReceiveFullPush: (PushNotificationMessage *) message` - Получатель полных пуш-сообщений, необходимо вызывать при получении сообщений от `PushServerAPI` в методе `setOnPushMessagesReceived`. Возвращает `THRMessageRecieveState` - `THRMessageRecieveStateAccepted` - если сообщение распознано как принадлежащее библиотеке Threads, `THRMessageRecieveStateNotAccepted` - если сообщение не распознано. 

* `(instancetype) threads` - Возвращает синглтон Threads

#### Свойства и методы объекта Threads
* `NSString *clientId` - Текущий идентификатор клиента
* `NSString *clientName` - Текущее имя клиента
* `NSString *data` - Текущие кастомные данные
* `BOOL debugLogggingEnabled` - Включено ли дебаг логирование
* `NSString *helloTitle` - Заголовок приветствия (показывается при пустом списке сообщений)
* `NSString *helloDescription` - Текст приветствия (показывается при пустом списке сообщений)
* `BOOL fragmented` - Показывается ли чат внутри вью (YES) или на полный экран (NO)
* `NSInteger unreadedMessagesCount` - Возвращает количество непрочитанных сообщений
* `void (^unreadedMessagesCountChanged)(NSInteger unreadedCount)` - Блок, который будет вызываться при измении количества непрочитанных `unreadedMessagesCount` (устанавливается [[Threads threads] setUnreadedMessagesCountChanged:^(NSInteger messagesCount) { ... }]`
* `- (BOOL) threadsIsVisible` - Возвращает YES если чат виден на экране

