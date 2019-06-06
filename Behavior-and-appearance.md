### Multichat – opening the correct chat from the push
See the example in the demo application.   
You need to check that the push-notification belongs to Threads and retrieve `appMarker` from it. 
```
if ([Threads isThreadsOriginPush: (NSDictionary*) userInfo]) {
    NSString* appMarker = [Threads getAppMarkerFromPush: userInfo]
    //Starting the aproriate chat for received appMarker
}
```

### Setting the text on the empty chat screen

Call the following methods to set the text on the empty chat screen 
* `[Threads setHelloTitle:@"Заголовок”]` - title, short text of the large font
* `[Threads setHelloDescription:@”Описание”]` - subtitle, longer text of the smaller font

### Tracking of the number of unread messages
You can acquire the number of the unread messages in the following way:  
* `[[Threads threads] unreadedMessagesCount]` - return the number of unread messages
* `[[Threads threads] setUnreadedMessagesCountChanged:^(NSInteger messagesCount)` - execute the block when the number of unread messages change

### Keypad

Methods of the keypad showing/hiding: `hideKeyboard`, `showKeyboard`. The methods place and remove focus from the input field. 

### Input Toolbar - hiding

If the main application has the side menu, the toolbar of input filed may remain opened. To avoid this the library provides two static methods:
* `[Threads showToolbarAnimated:(BOOL)animated]`
* `[Threads hideToolbarAnimated:(BOOL)animated]`

ПWhen the side menu is opened (or in the completion block of a gesture opening the side menu) call the method to hide the toolbar. Respectively when closing call the method to show. 

### Input Toolbar - bottom margin

If the main application can change the height of a tabBar or toolBar at the bottom of the screen, use the method  
`[Threads setMessageInputInset:(CGFloat)inset animated:(BOOL)animated]`

### Hiding information about operator

Set the attribute `clientcanShowSpecialistInfo` to hide information about the operator from a client

### Configuration of the number of loaded messages

The library allows to configure the number of messages loaded from the chat history. By default, the number is equal to 50. To change this set the attribute `historyLoadingCount`

### Debug-screen

In some cases you might need the debug mode which can provide some useful data. At the moment the library can log all incoming push notifications from the time of the application launch.  
To enable debug-screen launch the application with the configured attribute:
`attrs.navigationBarVisible = YES;`
`attrs.canShowDebugScreen = YES;`

Also you need to turn on the visibility of the navigation bar because the button leading to the debug screen is located in the navigation bar.

### Debug-logging
`[Threads setDebugLoggingEnabled: (BOOL) enabled]`, by default the logging is disabled.

## Configuration of THRAttributes

[[Visual layout]]

`+ (instancetype) defaultAttributes` - return default settings.

You can set the following attributes:

#### Navigation behavior
   * `shouldAnimateShowNavigation` - показывать ли анимацию открытия чата (полный экран)
   * `shouldAnimatePopNavigation` - показывать ли анимацию закрытия чата (полный экран)

#### Внешний вид navigationBar  
   * `statusBarStyle` - стиль статус бара, применяется только при интеграции чата на полный экран `default: UIStatusBarStyleLightContent`
   * `navigationBarVisible` - признак, определяет, отображается ли шапка чата (по умолчанию скрыта)
   * `navigationBarBackgroundColor` - фоновый цвет шапки чата
   * `navigationBarTintColor` - цвет шрифта и иконок в шапке чата
   * `navigationBarItemFont` - шрифт кнопок в шапке чата
   * `navigationBarTitleFont` - шрифт основного текста в шапке чата
   * `navigationBarSubtitleFont` - шрифт подзаголовка в шапке чата
   * `chatStateNotConnectedTitle` - заголовок чата при отсутствии связи, по умолчанию "Контакт центр"
   * `chatStateReadyTitle` - заголовок чата готового к работе, по умолчанию "Контакт центр"
   * `navigationBarSubtitleShowOrgUnit` - показывать ли подразделение агента, по-умолчанию выключено

#### Приветственный экран (отображается, пока в чате нет сообщений)
   * `backgroundColor` - фоновый цвет чата
   * `placeholderImage` - изображение на пустом экране
   * `placeholderTitleColor` - цвет основного текста на пустом экране
   * `placeholderSubtitleColor` - цвет описания на пустом экране
   * `placeholderTitleFont` - шрифт основного текста на пустом экране
   * `placeholderSubtitleFont` - шрифт описания на пустом экране

#### Внешний вид поля ввода сообщения
   * `attachButtonColor` - основной цвет кнопки отправки файла
   * `attachButtonHighlightColor` - цвет нажатой кнопки отправки файла
   * `sendButtonColor` - основной цвет отправки сообщений
   * `sendButtonHighlightColor` - цвет нажатой кнопки отправки сообщений
   * `sendButtonDisabledColor` - цвет неактивной кнопки отправки сообщений
   * `sendButtonFont` - шрифт на кнопке отправки сообщений
   * `myMessageFont` - шрифт текста набираемого сообщения
   * `toolbarTintColor` - цвет подсветки элементов в цитируемом сообщении 
   * `toolbarQuotedMessageAuthorFont` - шрифт для имени автора в цитируемом сообщении 
   * `toolbarQuotedMessageFont` - шрифт для текста цитируемого сообщения
   * `toolbarQuotedMessageAuthorColor` - цвет для имени автора в цитируемом сообщении 
   * `toolbarQuotedMessageColor` - цвет для текста цитируемого сообщения

#### Внешний вид индикатора ожидания оператора
   * `waitingSpecialistSpinnerColor` - цвет индикатора загрузки
   * `waitingSpecialistBgColor` - цвет фона индикатора загрузки
   * `waitingSpecialistBorderColor` - цвет границ индикатора загрузки
   * `waitingSpecialistBorderWidth` - толщина границ индикатора загрузки
   * `showWaitingForSpecialistProgress` - признак, отображать ли индикатор загрузки при поиске оператора

#### “Общие” настройки сообщений

   * `bubbleMessageFont` -  шрифт в текстах сообщений
   * `bubbleTimeFont` - шрифт времени отправки сообщения
   * `failedMessageFont` - шрифт для предупреждения "Сообщение не отправлено"
   * `messageHeaderFont` - шрифт для даты сообщений
   * `quoteAuthorFont` - шрифт для имени автора цитированного сообщения
   * `quoteMessageFont` - шрифт для текста цитированного сообщения
   * `quoteTimeFont` - шрифт для времени цитированного сообщения
   * `quoteFilesizeFont` - шрифт для размера цитированоого файла
   * `messageBubbleFilledMaskImage` - изображение маски для сообщений (png-файл, заполненный бабл с прозрачным фоном)
   * `messageBubbleStrokedMaskImage` - изображение маски для сообщений (png-файл, контур бабла с прозрачным фоном)
   * `emptyImageColor` - цвет незагруженного изображения
   * `commonMessageAvatarSize` - размер аватара несистемного сообщения в pt.
   * `timeAndStatusBackgroundColor` - цвет подложки статуса и времени на сообщениях с картинкой

#### Системные сообщения
   * `systemMessageAvatarSize` - размер аватара в системном сообщении
   * `specialisConnectTitleFont` - шрифт текста с именем подключившегося оператора
   * `specialisConnectSubtitleFont` - шрифт дополнительного текста под именем оператора ("подключился к диалогу")
   * `specialisConnectTitleColor` - цвет текста с именем подключившегося оператора
   * `specialisConnectSubtitleColor` - цвет дополнительного текста под именем оператора ("подключился к диалогу")
   * `typingText` - текст, для индикатора тайпинга (если текст будет не задан, будет отображаться стандартная для чата анимированная view)
   * `typingTextFont` - шрифт текста тайпинга
   * `typingTextColor` - цвет текста тайпинга
   * `scheduleIcon` - иконка системного сообщения "Чат недоступен"
   * `scheduleAlertColor` - цвет текста системного сообщения "Чат недоступен"
   * `scheduleAlertFont` - шрифт текста системного сообщения "Чат недоступен"

#### Входящие сообщения
   * `incomingBubbleStroked` - (BOOL) должен ли фон входящего сообщения быть контурным
   * `incomingBubbleColor` - цвет фона/контура входящего сообщения
   * `incomingBubbleTextColor` - цвет текста входящего сообщения
   * `incomingTimeColor` - цвет времени отправки входящего сообщения
   * `showIncomingAvatar` - показывать ли аватар специалиста во входящих сообщениях
   * `incomingQuoteSeparatorColor` - цвет вертикальной черты во входящем сообщении с цитатой
   * `incomingQuoteAuthorColor` - цвет имени автора во входящем сообщении с цитатой
   * `incomingQuoteMessageColor` - цвет текста во входящем сообщении  с цитатой
   * `incomingQuoteTimeColor` - цвет времени отправки во входящем сообщении  с цитатой
   * `incomingQuoteFilesizeColor` - цвет размера файла во входящем сообщении с цитатой
   * `incomingFileIconTintColor` - цвет иконки файла во входящем сообщении 
   * `incomingFileIconBgColor` - фон индикатора загрузки файла во входящем сообщении
   * `incomingMediaTimeColor` - цвет времени отправки во входящем сообщении с ка
   * `incomingBubbleLinkColor` - цвет ссылок

#### Исходящие сообщения
   * `failedBubbleStroked` - (BOOL) должен ли фон неотправленного сообщения быть контурным
   * `failedBubbleColor` - цвет фона/контура неотправленного сообщения
   * `outgoingBubbleStroked` - (BOOL) должен ли фон отправленного сообщения быть контурным
   * `outgoingBubbleColor` - цвет фона/контура отправленного сообщения
   * `outgoingBubbleTextColor` - цвет текста отправленного сообщения
   * `outgoingTimeColor` - цвет времени отправки исходящего сообщения
   * `outgoingPendingStatusColor`, `outgoingDeliveredStatusColor`, `outgoingReadStatusColor` - цвета иконок статусов отправки сообщения
   * `avatarPlaceholderImage` - заглушка для несуществующих аватаров
   * `outgoingQuoteSeparatorColor` - цвет разделителя в исходящем сообщении с цитатой
   * `outgoingQuoteAuthorColor` - цвет имени автора в исходящем сообщении с цитатой
   * `outgoingQuoteMessageColor` - цвет текста цитаты в исходящем сообщении 
   * `outgoingQuoteTimeColor` - цвет времени отправки цитированного исходящего сообщения
   * `outgoingQuoteFilesizeColor` - цвет размера файла в цитированном исходящем сообщении
   * `outgoingMediaTimeColor` - цвет времени отправки исходящего сообщения с картинкой
   * `outgoingMediaPendingStatusColor`, `outgoingMediaDeliveredStatusColor`, `outgoingMediaReadStatusColor` - цвета иконок статусов отправки сообщений с картинкой
   * `outgoingBubbleLinkColor` - цвет ссылок

#### Поиск сообщений
   * `searchScopeBarTintColor` - цвет подсветки scopeBar-а экрана поиска сообщений (переключение режимов поиска - сообщения, изображения, файлы)
   * `searchBarTextColor` - цвет текста в строке поиска
   * `searchBarTintColor` - цвет каретки в строке поиска
   * `searchScopeBarFont` - шрифт текста в scopeBar-е
   * `searchBarTextFont` - шрифт текста в строке поиска
   * `clearSearchIcon` - иконка для кнопки "Очистить" в строке поиска
   * `findedMessageHeaderTextColor` - цвет текста в шапке таблицы с результатами поиска
   * `findedMessageHeaderBackgroundColor` - фон шапки таблицы с результатами поиска
   * `findedMessageHeaderTextFont` - шрифт текста в шапке таблицы с результатами поиска
   * `findMoreMessageTextColor` - цвет текста в кнопке "Найти еще" в поиске
   * `findMoreMessageTextFont` - шрифт текста в кнопке "Найти еще" в поиске
   * `searchMessageAuthorTextColor` - цвет имени автора найденного сообщения
   * `searchMessageTextColor` - цвет текста найденного сообщения
   * `searchMessageDateTextColor` - цвет даты отправки найденного сообщения
   * `searchMessageFileTextColor` - цвет имени файла в найденном сообщении
   * `searchMessageMatchTextColor` - цвет "совпадения" поискового запроса в тексте найденного сообщения (если поисковый запрос “Прив”, в сообщении с текстом “Привет” подстрока”Прив” выделится этим цветом)
   * `searchMessageAuthorTextFont` - шрифт имени автора найденного сообщения
   * `searchMessageTextFont` - шрифт текста найденного сообщения
   * `searchMessageDateTextFont` - шрифт даты отправки найденного сообщения
   * `searchMessageFileTextFont` - шрифт имени файла в найденном сообщении
   * `searchMessageMatchTextFont` - шрифт "совпадения" поискового запроса в тексте найденного сообщения 

#### Отправка фотографий в чат
   * `photoPickerToolbarTintColor` - цвет кнопок "Отправить" и “Отменить” на экранах выбора фотографий и альбомов
   * `photoPickerToolbarButtonFont` - шрифт текста кнопок "Отправить" и “Отменить” на экранах выбора фотографий и альбомов
   * `photoPickerCheckmarkIcon` - иконка для отмеченной для отправки фотографии
   * `photoPickerEmptyCheckmarkIcon` - иконка для неотмеченной для отправки фотографии
   * `photoPickerSheetTextColor` - цвет шрифта в pickerSheet-е со списком фотографий
   * `photoPickerSheetTextFont` - шрифт в pickerSheet-е со списком фотографий

#### Просмотр файла\изображения
   * `fileViewerNavBarBackgroundColor` - цвет навбара на экране просмотра файлов\изображений 
   * `fileViewerNavBarTintColor` - цвет контролов навбара
   * `fileViewerBackgroundColor` - цвет фона
   * `fileViewerTitleColor` - цвет заголовка 
   * `fileViewerTitleFont` - шрифт заголовка

#### Опросы
   * `surveyTextColor` - цвет основного текста опроса
   * `surveyTextFont` - шрифт основного текста опроса
   * `surveyCompletionColor` - цвет текста завершения опроса
   * `surveyCompletionFont` - шрифт текста завершения опроса
   * `iconStarRatingEmty` - иконка заполненного рейтинга - передавать как темплейт `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconStarRatingFull` - иконка пустого рейтинга - передавать как темплейт `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `starRatingColorEnabled` - цвет заполненной иконки рейтинга опроса
   * `starRatingColorDisabled` - цвет пустой иконки рейтинга опроса
   * `starRatingColorCompleted` - цвет иконки рейтинга завершенного опроса
   * `iconLikeEmpty` - иконка не выбранного положительного ответа бинарного опроса - передавать как темплейт `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconLikeFull` - иконка выбранного положительного ответа бинарного опроса - передавать как темплейт `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconDislikeEmpty` - иконка не выбранного отлицательного ответа бинарного опроса - передавать как темплейт `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconDislikeFull` - иконка выбранного отрицательного ответа бинарного опроса - передавать как темплейт `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `likeRatingColorEnabled` - цвет выбранной иконки ответа на бинарный опрос
   * `likeRatingColorDisabled` - цвет не выбранной иконки ответа на бинарный опрос
   * `likeRatingColorCompleted` - цвет иконки выбранного ответа завершенного бинарного опроса
   * `likeLabelOnStarColor` - цвет текста на иконке завершенного опроса
   * `likeLabelUnderStarColor` - цвет текста под иконкой завершенного опроса

#### Опрос досрочного завершения обращения
   * `closeThreadSurveyText` - текст запроса
   * `closeThreadSurveyAnswerClose` - текст ответа, закрывающего обращение
   * `closeThreadSurveyAnswerContinue` - текст ответа, продолжающего обращение

#### Дополнительные параметры
   * `canShowSpecialistInfo` - можно ли открыть экран с информацией об операторе
   * `navigationBarVisible` - видимость шапки (навигейшн бара)
   * `canShowDebugScreen` - разрешен ли просмотр debug-экрана
   * `customHTTPHeadersForDataStore` - набор пользовательских HTTP-заголовков для датастора
   * `historyLoadingCount` - количество сообщений, загружаемых при запросе истории
   * `refreshColor` - цвет индикатора подгрузки сообщений
