Threads-iOS SDK

Руководство по интеграции и настройке библиотеки

# Интеграция

Для того, чтобы подключить библиотеку к существующему проекту необходимо выполнить следующие действия.

## Подключение библиотеки PushServerAPI

Фреймворк Threads-iOS работает на основе библиотеки PushServerAPI, который отвечает за прием пуш-уведомлений. Для работы чата необходимо в первую очередь настроить работу пушей согласно документации по настройке PushServerAPI.

## Настройка приема пуш-уведомлений

Для того, чтобы обработка push-уведомлений чатом не конфликтовала с какой либо обработкой push-ей основным приложением, код для обработки сообщений был вынесен во внешний доступ. Чтобы настроить прием сообщений чатом необходимо:

1. Перейти в AppDelegate вашего приложения

2. 2) Импортируйте заголовочные файлы <PushServerAPI/PushServerAPI.h> и <Threads/Threads.h>

3. В методе didFinishLaunchingWithOptions: добавьте следующий код:

### Для версии Threads-iOS 0.3.x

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

### Для версии Threads-iOS 0.4.0 и выше

    [[PushServerAPI default] setOnPushMessagesReceived: ^(NSArray<PushNotificationMessage *> *messages) {
        for(PushNotificationMessage *message in messages) {
            THRMessageRecieveState state = [Threads didReceiveFullPush: message];
            if(state == THRMessageRecieveStateAccepted) {
                NSLog(@"Full Push accepted by chat");
            } else {
                NSLog(@"Full Push not accepted by chat");
            }
        }
    }];

Если хэндлеры по приему пуш-уведомлений у вас уже были настроены, просто измените его блок, ориентируясь на пример выше.

4. В реализованных методах didReceiveRemoteNotification: и didReceiveRemoteNotification:fetchCompletionHandler: интерфейса UIApplicationDelegate и, если используется UNUserNotificationCenter - в методе userNotificationCenter:willPresentNotification интерфейса UNUserNotificationCenterDelegate, добавьте следующий код:  

        //если completionHandler отсутствует, достаточно передать nil в методе ниже
        THRMessageRecieveState state = [Threads didReceiveShortPush: userInfo handler: completionHandler];
        if(state == THRMessageRecieveStateAccepted) {
            NSLog(@"Short Push accepted by chat");
        } else {
            NSLog(@"Short Push not accepted by chat");
        }

### Для версии Threads-iOS 0.3.x

В переменной state после вызова метода [[Threads threads] didRecievePushMessage: message] может быть записано одно из трех значений:

* THRMessageRecieveStateAccepted - пуш-уведомление принято чатом

* THRMessageRecieveStateAlreadyExist - пуш-уведомление (дубликат) принято чатом

* THRMessageRecieveStateNotAccepted - пуш-уведомление не принято чатом, в этом случае необходимо добавить обработку пуша в приложение

### Для версии Threads-iOS 0.4.0 и выше

В переменной state после вызова метода [[Threads threads] didRecievePushMessage: message] может быть записано одно из двух значений:

* THRMessageRecieveStateAccepted - пуш-уведомление принято чатом

* THRMessageRecieveStateNotAccepted - пуш-уведомление не принято чатом, в этом случае необходимо добавить обработку пуша в приложение

## Конфигурация push-сервиса

Для того, чтобы библиотека корректно могла устанавливать соединение с сервисом push-уведомлений, вам необходимо добавить несколько параметров в файл Info.plist вашего проекта.

<key>PS_API_CONFIG</key>

	<dict>

		<key>PS_FILE_UPLOAD_URL</key>

		<string>YOUR_DATASTORE_URL</string>

		<key>PS_HISTORY_URL</key>

		<string>YOUR_HISTORY_URL</string>

		<key>PS_NEED_AUTOMATICALLY_GENERATE_DEVICE_UID</key>

		<false/>
		<key>PS_ALLOW_SEND_DISABLE_STATUS</key><false/>

		<key>PS_PRIMARY_URL</key>

		<string>YOUR_MAIN_SERVER_KEY</string>

		<key>PS_PROVIDER_UID</key>

		<string>YOUR_PROVIDER_UID</string>

		<key>PS_URLS</key>

		<dict>

			<key>YOUR_MAIN_SERVER_KEY</key>

			<string>YOUR_MAIN_SERVER_URL</string>

		</dict>

		<key>PUSH_MESSAGE_TYPE</key>

		<strin

Сконфигурировать необходимо свойства PS_PROVIDER_UID, general_server, PS_FILE_UPLOAD_URL, PS_HISTORY_URL. Значения этих переменных уточняйте у менеджера, ответственного за подключение.

## Конфигурация библиотеки

Перед тем, как начать регистрацию текущего устройства, необходимо задать идентификатор клиента. Его вы придумываете сами, но он должен быть уникален. Проще всего использовать номер телефона пользователя.

Далее следует задать и имя пользователя. Если имя пользователя задавать не необходимости, то следует вызвать метод [Threads setClientName: @"”], передав в нее пустую строку. Начиная с версии библиотеки 0.3.3 и выше можно не вызывать данный метод.

Для упрощения задачи напишем функцию конфигурирования библиотеки:

- (void) configureThreads {

    THRAttributes* attr = [[THRAttributes alloc] init];

    //установка атрибутов

    [Threads setAttributes: attr];

    [Threads setClientId:self.phoneField.text];

    if([self.nameField.text isEqualToString:@""]){

        [Threads setClientName:self.phoneField.text];

    } else {

        [Threads setClientName:self.nameField.text];

    }

}

Для передачи дополнительных данных при подключении - есть метод  `Threads setData: (NSString) data` - эти данные будут переданы в сообщении `CLIENT_INFO` в поле `data`.  

Обратите внимание, что перед тем как открыть окно с чатом, необходимо задать его атрибуты. Атрибуты позволяют персонализировать чат - выбирать цвета, иконки по умолчанию и прочее. Более подробно об этом можно прочитать в главе "[Установка атрибутов](#heading=h.99g2qkv3piep)". Если вы хотите использовать атрибуты по умолчанию, то используйте статический метод [THRAttributes defaultAttributes].

## Регистрация пользователя

Так как попытка зарегистрировать устройство на push-сервисе удается не с первого раза, проще всего написать отдельную функцию регистрации. Состояние регистрации вернется в переменной state в completion-блоке, исходя из которой можно либо открыть окно чата (state = YES), либо попытаться зарегистрировать пользователя еще раз (при state = NO):

- (void) registerAndShow {

    [Threads registerClientWithCompletion:^(BOOL state) {

        if (state)

            [Threads show];

        else

            [self registerAndShow];

    }];

}

Остановка получения пушей - для того чтобы перестать получать пуши для текущего clientId - нужно вызвать метод [Threads logout].

*Внимание:* Данные методы необходимо выполнять в том числе и тогда, когда происходит перелогин с одного аккаунта на другой в основном приложении

Вы можете показать чат в вашем приложении несколькими способами:

* [Threads show] - открывает чат в отдельном окне поверх вашего приложения

* [Threads showInView:(UIView *)view parentController:(UIViewController *)parentController bottomSpacing:(CGFloat)spacing  - добавляет чат как дочерний контроллер на указанный parentController в указанный view (контейнер) (атрибут spacing добавлен для корректной работы библиотеки в самописных tabController-ах, spacing - высота tabBar-а приложения)



## Получение истории сообщений из настраиваемого источника

В библиотеке есть возможность получить историю сообщений из любого источника, умеющего возвращать массив сообщений в специальном формате. Для настройки источника необходимо в файле Info.plist основного приложения внутри словаря PS_API_CONFIG (словарь вы должны были настроить на этапе подключения библиотеки PushServerAPI) создать текстовое поле PS_HISTORY_URL

Пример правильной иерархии:

<key>PS_API_CONFIG</key>

	<dict>

		<key>PS_FILE_UPLOAD_URL</key>

		<string>YOUR_FILE_UPLOAD_URL</string>

		<key>PS_HISTORY_URL</key>

		<string>YOUR_HISTORY_URL</string>

		<key>PS_NEED_AUTOMATICALLY_GENERATE_DEVICE_UID</key>

		<false/>

		........

	</dict>

Значением поля PS_HISTORY_URL должна быть валидная ссылка на датастор.

Внимание: Необходимо, чтобы ссылка не содержала суффикса history, потому что библиотека сама добавит его. К тому же, ссылка должна заканчиваться символом "/".

Внимание: Если поле PS_HISTORY_URL будет отсутствовать, история будет загружаться методом по умолчанию. 

Пример правильной ссылки: https://mydatastore.com/

Пример неправильной ссылки 1: https://mydatastore.com - нет символа "/" в конце

Пример неправильной ссылки 2: https://mydatastore.com/history - есть суффикс "history" в конце

### Настройка количества загружаемых сообщений

Библиотека позволяет настроить количество сообщений, которое загружается из истории. По умолчанию загружается 50 сообщений. Для изменения необходимо задать атрибут historyLoadingCount

### Пользовательские HTTP-заголовки

Настраиваемый источник истории сообщений может потребовать отправку дополнительных HTTP-заголовков. Для этого необходимо задать соответствующий атрибут под названием customHTTPHeadersForDataStore.

Это объект класса NSDictionary, где ключами и значениями выступают строки (NSString). Чтобы задать пользовательские HTTP-заголовки, достаточно проинициализировать переменную customHTTPHeadersForDataStore:

  attrs.customHTTPHeadersForDataStore =

    @{@"http_header_key_1" : @"http_header_value_1",

      @"http_header_key_2" : @"http_header_value_2"};

  

# Debug-экран

В некоторых случаях может пригодиться debug-режим, который предоставляет некую полезную информацию. В настоящий момент библиотека умеет логгировать все пришедшие пуш-уведомления с момента запуска приложения.

Для включения debug-экрана необходимо запустить приложение с настроенным атрибутом:

attrs.navigationBarVisible = YES;

attrs.canShowDebugScreen = YES;

Обратите внимание, что недостаточно разрешить просмотр debug-экрана - необходимо включить видимость шапки, т.к. кнопка, ведущая на debug-экрана находится на навигейшн-баре.
