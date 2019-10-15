- [Конфигурация MFMSPushLite](#user-content-Конфигурация-mfmspushlite)
- [Обработчик ошибок](#user-content-Обработчик-ошибок)
- [Доступ к входящим сообщениям](#user-content-Доступ-к-входящим-сообщениям)
- [Количество непрочитанных сообщений](#user-content-Количество-непрочитанных-сообщений)

## Конфигурация MFMSPushLite

Если Вам необходмо конфигурировать инициализацию библиотеки MFMSPushLite, то реализуйте следующий метод:

```objective-c
- (id<PushServerApiConfigDataSource>)threads:(Threads *)threads configurePushServerApiFor:(MFMSPushLite *)mfmsPushLite;
```

## Обработчик ошибок

Метод возвращает ошибку в случае возникновения во время регистрации и работы `Threads`:

```objective-c
- (void)threads:(Threads *)threads didReceiveError:(NSError *)error;
```

## Доступ к входящим сообщениям

Если вы используете пуш-нотификации MFMS - в этом методе можно получить full-сообщения.

```objective-c
- (void)threads:(Threads *)threads didReceiveFullMessages:(NSArray<PushNotificationMessage *> *)messages;
```

## Количество непрочитанных сообщений

Метод возвращает количество непрочитанных сообщений:

```objective-c
- (void)threads:(Threads *)threads unreadMessagesCount:(NSUInteger)unreadMessagesCount;
```