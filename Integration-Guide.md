Threads-iOS SDK

Руководство по интеграции и настройке библиотеки

2017

Оглавление

[[TOC]]

# Введение

Данный документ представляет собой руководство разработчика, описывающее порядок работы по подключению библиотеки Threads-iOS в мобильное приложение. В документе приводится общая схема работы библиотеки, а также необходимая информация по интеграции и настройке библиотеки.

# Назначение

Библиотека обеспечивает регистрацию push-устройств на сервере, а также прием и отправку сообщений следующих типов:

1. Текстовое сообщение

2. Сообщение, содержащее изображение

3. Текстовое сообщение с цитатой, где цитата может быть сообщением следующих типов:

    1. Текстовое сообщение

    2. Сообщение, содержащее изображение

    3. Сообщение, содержащее файл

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

		<string>https://datastore.threads.im/files</string>

		<key>PS_HISTORY_URL</key>

		<string>https://datastore.threads.im/history</string>

		<key>PS_NEED_AUTOMATICALLY_GENERATE_DEVICE_UID</key>

		<false/>
		<key>PS_ALLOW_SEND_DISABLE_STATUS</key><false/>

		<key>PS_PRIMARY_URL</key>

		<string>testserver</string>

		<key>PS_PROVIDER_UID</key>

		<string>PH5AckgzOkYoSz82QVN1M2ovcChjSUFSVCtqL1MmRjkucXFkWCQzfj4K</string>

		<key>PS_URLS</key>

		<dict>

			<key>testserver</key>

			<string>https://pushserver.mfms.ru/brooma</string>

		</dict>

		<key>PUSH_MESSAGE_TYPE</key>

		<strin

Сконфигурировать необходимо свойства PS_FILE_UPLOAD_URL, PS_PROVIDER_UID и general_server. Значения этих переменных уточняйте у менеджера, ответственного за подключение.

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

## Установка текста на пустом экране чата

Вы можете установить текст на пустом экране чата, необходимо воспользоваться методами 
* [Threads setHelloTitle:@"Заголовок”] - заголовок, короткий текст крупным шрифтом
* [Threads setHelloDescription:@”Описание”] - подзаголовок, более длинный текст шрифтом меньше

## Получение количества непрочитанных сообщений
Вы можете получить число не прочитанных сообщений следующими способами:
* [[Threads threads] unreadedMessagesCount] - возвращает число непрочитанных сообщений
* [[Threads threads] setUnreadedMessagesCountChanged:^(NSInteger messagesCount) - выполняет блок при изменнии количества непрочитанных сообщений

## Установка атрибутов

Вы можете задать следующие атрибуты:

1. Внешний вид navigationBar

    1. navigationBarVisible - признак, определяет, отображается ли шапка чата (по умолчанию скрыта)

    2. navigationBarBackgroundColor - фоновый цвет шапки чата

    3. navigationBarTintColor - цвет шрифта и иконок в шапке чата

    4. navigationBarItemFont - шрифт кнопок в шапке чата

    5. navigationBarTitleFont - шрифт основного текста в шапке чата

    6. navigationBarSubtitleFont - шрифт подзаголовка в шапке чата

2. Внешний вид placeholder (пустой экран до начала общения)

    7. backgroundColor - фоновый цвет чата

    8. placeholderImage - изображение на пустом экране

    9. placeholderTitleColor - цвет основного текста на пустом экране

    10. placeholderSubtitleColor - цвет описания на пустом экране

    11. placeholderTitleFont - шрифт основного текста на пустом экране

    12. placeholderSubtitleFont - шрифт описания на пустом экране

3. Внешний вид поля ввода сообщения

    13. attachButtonColor - основной цвет кнопки отправки файла

    14. attachButtonHighlightColor - цвет нажатой кнопки отправки файла

    15. sendButtonColor - основной цвет отправки сообщений

    16. sendButtonHighlightColor - цвет нажатой кнопки отправки сообщений

    17. sendButtonDisabledColor - цвет неактивной кнопки отправки сообщений

    18. sendButtonFont - шрифт на кнопке отправки сообщений

    19. myMessageFont - шрифт текста набираемого сообщения

    20. toolbarTintColor - цвет подсветки элементов в цитируемом сообщении 

    21. toolbarQuotedMessageAuthorFont - шрифт для имени автора в цитируемом сообщении 

    22. toolbarQuotedMessageFont - шрифт для текста цитируемого сообщения

    23. toolbarQuotedMessageAuthorColor - цвет для имени автора в цитируемом сообщении 

    24. toolbarQuotedMessageColor - цвет для текста цитируемого сообщения

4. Внешний вид индикатора ожидания оператора

    25. waitingSpecialistSpinnerColor - цвет индикатора загрузки

    26. waitingSpecialistBgColor - цвет фона индикатора загрузки

    27. waitingSpecialistBorderColor - цвет границ индикатора загрузки

    28. waitingSpecialistBorderWidth - толщина границ индикатора загрузки

    29. showWaitingForSpecialistProgress - признак, отображать ли индикатор загрузки при поиске оператора

5. “Общие” настройки сообщений

    30. bubbleMessageFont -  шрифт в текстах сообщений

    31. bubbleTimeFont - шрифт времени отправки сообщения

    32. failedMessageFont - шрифт для предупреждения "Сообщение не отправлено"

    33. messageHeaderFont - шрифт для даты сообщений

    34. quoteAuthorFont - шрифт для имени автора цитированного сообщения

    35. quoteMessageFont - шрифт для текста цитированного сообщения

    36. quoteTimeFont - шрифт для времени цитированного сообщения

    37. quoteFilesizeFont - шрифт для размера цитированоого файла

    38. messageBubbleFilledMaskImage - изображение маски для сообщений (png-файл, заполненный бабл с прозрачным фоном)

    39. messageBubbleStrokedMaskImage - изображение маски для сообщений (png-файл, контур бабла с прозрачным фоном)

    40. emptyImageColor - цвет незагруженного изображения
    
    41. commonMessageAvatarSize - размер аватара несистемного сообщения в pt.

    42. timeAndStatusBackgroundColor - цвет подложки статуса и времени на сообщениях с картинкой

6. Системные сообщения

    1. systemMessageAvatarSize - размер аватара в системном сообщении

    41. specialisConnectTitleFont - шрифт текста с именем подключившегося оператора

    42. specialisConnectSubtitleFont - шрифт дополнительного текста под именем оператора ("подключился к диалогу")

    43. specialisConnectTitleColor - цвет текста с именем подключившегося оператора

    44. specialisConnectSubtitleColor - цвет дополнительного текста под именем оператора ("подключился к диалогу")

    45. typingText - текст, для индикатора тайпинга (если текст будет не задан, будет отображаться стандартная для чата анимированная view)

    46. typingTextFont - шрифт текста тайпинга

    47. typingTextColor - цвет текста тайпинга

    48. scheduleIcon - иконка системного сообщения "Чат недоступен"

    49. scheduleAlertColor - цвет текста системного сообщения "Чат недоступен"

    50. scheduleAlertFont - шрифт текста системного сообщения "Чат недоступен"

7. Входящие сообщения

    51. incomingBubbleStroked - (BOOL) должен ли фон входящего сообщения быть контурным
    
    52. incomingBubbleColor - цвет фона/контура входящего сообщения

    52. incomingBubbleTextColor - цвет текста входящего сообщения

    52. incomingTimeColor - цвет времени отправки входящего сообщения

    53. showIncomingAvatar - показывать ли аватар специалиста во входящих сообщениях

    54. incomingQuoteSeparatorColor - цвет вертикальной черты во входящем сообщении с цитатой

    55. incomingQuoteAuthorColor - цвет имени автора во входящем сообщении с цитатой

    56. incomingQuoteMessageColor - цвет текста во входящем сообщении  с цитатой

    57. incomingQuoteTimeColor - цвет времени отправки во входящем сообщении  с цитатой

    58. incomingQuoteFilesizeColor - цвет размера файла во входящем сообщении с цитатой

    59. incomingFileIconTintColor - цвет иконки файла во входящем сообщении 

    60. incomingFileIconBgColor - фон индикатора загрузки файла во входящем сообщении

    61. incomingMediaTimeColor - цвет времени отправки во входящем сообщении с ка

8. Исходящие сообщения

    61. failedBubbleStroked - (BOOL) должен ли фон неотправленного сообщения быть контурным

    61. failedBubbleColor - цвет фона/контура неотправленного сообщения

    62. outgoingBubbleStroked - (BOOL) должен ли фон отправленного сообщения быть контурным

    62. outgoingBubbleColor - цвет фона/контура отправленного сообщения

    63. outgoingBubbleTextColor - цвет текста отправленного сообщения

    64. outgoingTimeColor - цвет времени отправки исходящего сообщения
    
    65. outgoingPendingStatusColor, outgoingDeliveredStatusColor, outgoingReadStatusColor - цвета иконок статусов отправки сообщения

    64. avatarPlaceholderImage - заглушка для несуществующих аватаров

    65. outgoingQuoteSeparatorColor - цвет разделителя в исходящем сообщении с цитатой

    66. outgoingQuoteAuthorColor - цвет имени автора в исходящем сообщении с цитатой

    67. outgoingQuoteMessageColor - цвет текста цитаты в исходящем сообщении 

    68. outgoingQuoteTimeColor - цвет времени отправки цитированного исходящего сообщения

    69. outgoingQuoteFilesizeColor - цвет размера файла в цитированном исходящем сообщении

    70. outgoingMediaTimeColor - цвет времени отправки исходящего сообщения с картинкой

    71. outgoingMediaPendingStatusColor, outgoingMediaDeliveredStatusColor, outgoingMediaReadStatusColor - цвета иконок статусов отправки сообщений с картинкой

9. Поиск сообщений

    70. searchScopeBarTintColor - цвет подсветки scopeBar-а экрана поиска сообщений (переключение режимов поиска - сообщения, изображения, файлы)

    71. searchBarTextColor - цвет текста в строке поиска

    72. searchBarTintColor - цвет каретки в строке поиска

    73. searchScopeBarFont - шрифт текста в scopeBar-е

    74. searchBarTextFont - шрифт текста в строке поиска

    75. clearSearchIcon - иконка для кнопки "Очистить" в строке поиска

    76. findedMessageHeaderTextColor - цвет текста в шапке таблицы с результатами поиска

    77. findedMessageHeaderBackgroundColor - фон шапки таблицы с результатами поиска

    78. findedMessageHeaderTextFont - шрифт текста в шапке таблицы с результатами поиска

    79. findMoreMessageTextColor - цвет текста в кнопке "Найти еще" в поиске

    80. findMoreMessageTextFont - шрифт текста в кнопке "Найти еще" в поиске

    81. searchMessageAuthorTextColor - цвет имени автора найденного сообщения

    82. searchMessageTextColor - цвет текста найденного сообщения

    83. searchMessageDateTextColor - цвет даты отправки найденного сообщения

    84. searchMessageFileTextColor - цвет имени файла в найденном сообщении

    85. searchMessageStatusTintColor - цвет индикатора статуса найденного сообщения (отправлено, доставлено)

    86. searchMessageMatchTextColor - цвет "совпадения" поискового запроса в тексте найденного сообщения (если поисковый запрос “Прив”, в сообщении с текстом “Привет” подстрока”Прив” выделится этим цветом)

    87. searchMessageAuthorTextFont - шрифт имени автора найденного сообщения

    88. searchMessageTextFont - шрифт текста найденного сообщения

    89. searchMessageDateTextFont - шрифт даты отправки найденного сообщения

    90. searchMessageFileTextFont - шрифт имени файла в найденном сообщении

    91. searchMessageMatchTextFont - шрифт "совпадения" поискового запроса в тексте найденного сообщения 

10. Отправка фотографий в чат

    92. photoPickerToolbarTintColor - цвет кнопок "Отправить" и “Отменить” на экранах выбора фотографий и альбомов

    93. photoPickerToolbarButtonFont - шрифт текста кнопок "Отправить" и “Отменить” на экранах выбора фотографий и альбомов

    94. photoPickerCheckmarkIcon - иконка для отмеченной для отправки фотографии

    95. photoPickerEmptyCheckmarkIcon - иконка для неотмеченной для отправки фотографии

    96. photoPickerSheetTextColor - цвет шрифта в pickerSheet-е со списком фотографий

    97. photoPickerSheetTextFont - шрифт в pickerSheet-е со списком фотографий

11. Опросы
    1. surveyTextColor - цвет основного текста опроса
    1. surveyTextFont - шрифт основного текста опроса
    1. surveyCompletionColor - цвет текста завершения опроса
    1. surveyCompletionFont - шрифт текста завершения опроса
    1. iconStarRatingEmty - иконка заполненного рейтинга (перавать как темплейт imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate)
    1. iconStarRatingFull - иконка пустого рейтинга (перавать как темплейт imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate)
    1. starRatingColorEnabled - цвет заполненной иконки рейтинга опроса
    1. starRatingColorDisabled - цвет пустой иконки рейтинга опроса
    1. starRatingColorCompleted - цвет иконки рейтинга завершенного опроса
    1. iconLikeEmpty - иконка не выбранного положительного ответа бинарного опроса (перавать как темплейт imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate)
    1. iconLikeFull - иконка выбранного положительного ответа бинарного опроса (перавать как темплейт imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate)
    1. iconDislikeEmpty - иконка не выбранного отлицательного ответа бинарного опроса (перавать как темплейт imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate)
    1. iconDislikeFull - иконка выбранного отрицательного ответа бинарного опроса (перавать как темплейт imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate)
    1. likeRatingColorEnabled - цвет выбранной иконки ответа на бинарный опрос
    1. likeRatingColorDisabled - цвет не выбранной иконки ответа на бинарный опрос
    1. likeRatingColorCompleted - цвет иконки выбранного ответа завершенного бинарного опроса
    1. likeLabelOnStarColor - цвет текста на иконке завершенного опроса
    1. likeLabelUnderStarColor - цвет текста под иконкой завершенного опроса

11. Опрос досрочного завершения обращения

    98. closeThreadSurveyText - текст запроса

    99. closeThreadSurveyAnswerClose - текст ответа, закрывающего обращение

    100. closeThreadSurveyAnswerContinue - текст ответа, продолжающего обращение

1. Дополнительные параметры

    1. canShowSpecialistInfo - можно ли открыть экран с информацией об операторе

    1. navigationBarVisible - видимость шапки (навигейшн бара)

    1. canShowDebugScreen - разрешен ли просмотр debug-экрана

    1. customHTTPHeadersForDataStore - набор пользовательских HTTP-заголовков для датастора

    1. historyLoadingCount - количество сообщений, загружаемых при запросе истории

    1. refreshColor - цвет индикатора подгрузки сообщений


# Дополнительные возможности

## Input Toolbar - скрытие

Если основное приложение имеет боковое меню, то при его открытии тулбар для ввода сообщения может остаться на экране. Для того, чтобы избавиться от этого эффекта, библиотека предоставляет два статических метода:

[Threads showToolbarAnimated:(BOOL)animated]

и 

[Threads hideToolbarAnimated:(BOOL)animated]

При открытии бокового меню (или в completion-блоке жеста, которое открывает боковое меню) необходимо вызвать метод скрытия тулбара. При закрытии, соответственно, метод открытия. 

## Input Toolbar - отступ снизу

Если основное приложение в процессе работы может изменить высоту tabBar-а или toolBar-а внизу экрана, в библиотеку добавлен метод

[Threads setMessageInputInset:(CGFloat)inset animated:(BOOL)animated]

## Блокировка информации об операторе

Если необходимо, чтобы клиент не мог увидеть информацию об операторе, можно при установке атрибутов задать соответствующий атрибут: canShowSpecialistInfo

## Получение истории сообщений из настраиваемого источника

В библиотеке есть возможность получить историю сообщений из любого источника, умеющего возвращать массив сообщений в специальном формате. Для настройки источника необходимо в файле Info.plist основного приложения внутри словаря PS_API_CONFIG (словарь вы должны были настроить на этапе подключения библиотеки PushServerAPI) создать текстовое поле PS_HISTORY_URL

Пример правильной иерархии:

<key>PS_API_CONFIG</key>

	<dict>

		<key>PS_FILE_UPLOAD_URL</key>

		<string>https://datastore.threads.im/files</string>

		<key>PS_HISTORY_URL</key>

		<string>https://datastore.threads.im/</string>

		<key>PS_NEED_AUTOMATICALLY_GENERATE_DEVICE_UID</key>

		<false/>

		........

	</dict>

Значением поля PS_HISTORY_URL должна быть валидная ссылка на датастор.

Внимание: Необходимо, чтобы ссылка не содержала суффикса history, потому что библиотека сама добавит его. К тому же, ссылка должна заканчиваться символом "/".

Внимание: Если поле PS_HISTORY_URL будет отсутствовать, история будет загружаться методом по умолчанию. 

Пример правильной ссылки: [https://datastore.threads.im/](https://datastore.threads.im/)

Пример неправильной ссылки 1: [https://datastore.threads.im](https://datastore.threads.im) (нет символа "/" в конце)

Пример неправильной ссылки 2: [https://datastore.threads.im/history](https://datastore.threads.im/history) (есть суффикс "history" в конце)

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

# История изменений

## Версия 2.30.0
1. Реализована работа при выклюяенных пушах ВАЖНО: необходимо изменение в интеграции: <key>PS_ALLOW_SEND_DISABLE_STATUS</key><false/> 
2. Реализованы опросы
3. Добавлена кастомизация опросов: см. раздел атрибутов “Опросы”.
4. Расширена кастомизация статуса и времени сообщения: timeAndStatusBackgroundColor, incomingTimeColor, incomingMediaTimeColor, outgoingTimeColor, outgoingPendingStatusColor, outgoingDeliveredStatusColor, outgoingReadStatusColor, outgoingMediaTimeColor, outgoingMediaPendingStatusColor, outgoingMediaDeliveredStatusColor, outgoingMediaReadStatusColor 
5. Расширена кастомизация фона сообщений - теперь можно указать будет ли фон сплошным, или контурным: incomingBubbleStroked, outgoingBubbleStroked, failedBubbleStroked
6. Убран статус сообщения из поиска
7. Поправлена EN локализация

## Версия 2.29.0
1. **ВАЖНО:** Убран автоматический логаут при входе под другим clientId. Теперь при логауте клиента нужно вызывать метод [Threads logout].

## Версия 2.28.0
1. **ВАЖНО:** Изменена интеграция: <key>PS_NEED_AUTOMATICALLY_GENERATE_DEVICE_UID</key>
<true/> (ранее нужно было указывать ключ false)
2. Добавлена кастомизация цвета иконок статуса сообщения
3. Добавлена кнопка прокрутки к последним сообщениям со счетчиком непрочитанных
4. Исправлено дублирование сообщений при частой смене clientId
5. Исправлена потенциальная ошибка отправки старой версии библиотеки после обновления приложения
6. Исправлена ошибка не срабатывающего метода hideToolbarAnimated
7. Добавлена кастомизация chatStateNotConnectedTitle, chatStateReadyTitle

## Версия 2.27.0
1. Добавлена поддержка Xcode9 и iOS11
2. Исправлена ошибка неприходящего режима работы чата

## Версия 0.4.2
1. Включен биткод
2. Добавлена настройка размера аватара несистемных сообщений
3. Добавлена возможность передачи кастомных данных разработчика
4. Исправлены мигания и пропажа картинок в цитируемых сообщениях

## Версия 0.4.1

1. Реализован опрос о досрочном завершении обращения

2. Реализован режим (не)доступности чата в нерабочие часы

## Версия 0.4.0

3. Обновлена библиотека PushServerAPI до версии 2.1.132

4. Обновлены методы скрытия и отображения тулбара

5. Реализована задача TM-124: после прочитанности сообщений с другого устройства, неактуальные пуши исчезают

## Версия 0.3.3

1. Исправлена ошибка на экране специалиста

2. Оптимизация работы поиска

3. TM-184: Реализована обработка сообщений типа MESSAGES_READ: сообщения отмечаются теперь не только по providerId, но и по backendId

4. TM-186: Исправлено отображение результатов поиска

5. TM-188: Исправлена секция ВСЕ при поиске: теперь там действительно все сообщения, а не только текстовые

6. Улучшена общая стабильность библиотеки

7. Добавлена возможность не задавать clientName

8. Добавлен метод [Threads version], который возвращает текущую версию библиотеки

9. Библиотека перестанет отдавать пуши чата основному приложению (при условии, что с бека будет приходить атрибут origin у каждого пуша)

10. В демо-приложении добавлена возможность выбрать дизайн

11. В демо-приложении отображается текущая используемая версия библиотеки

12. В демо-приложении есть возможность зайти в Debug-режим для просмотре всех пришедших пушей

## Версия 0.3.2

1. Исправлено отображение миниатюр фотографий

2. Исправлено TM-175: Скачет отправленное сообщение при отправке цитаты из МП

3. Исправлено ТМ-173: Съезжает поле ввода при попытке прикрепить вложение в сообщение с открытой клавиатурой и без доступа к фото

4. Исправлено ТМ-155: Режим доступности чата

5. Исправлено ТМ-163: Библиотека умеет синхронизировать историю (необходимо протестировать)

6. Если на беке отключить показ системных сообщений, приложение не будет отображать их

7. Если датастор отдает информацию о подключенном операторе, то при первом входе в чат - инфа о нем отобразится в шапке

8. При отправке вложений текст, введенный в тулбаре, теперь не стирается

9. В запросах к датастору отправляется User-Agent со следующим форматом: "User-Agent" = "iOS, osVersion=10.3.2, appVersion=0.9.8, libVersion=0.3.2, device=iPhone6,2"

# Визуальное описание атрибутов

[[/images/image_0.png|image alt text]]

[[/images/image_1.png|image alt text]]

[[/images/image_2.png|image alt text]]

[[/images/image_3.png|image alt text]]

[[/images/image_4.png|image alt text]]

[[/images/image_5.png|image alt text]]

[[/images/image_6.png|image alt text]]

[[/images/image_7.png|image alt text]]

[[/images/image_8.png|image alt text]]

