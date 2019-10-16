* `- (void)threads:(Threads *)threads unreadMessagesCount:(NSUInteger)unreadMessagesCount` - получение количества непрочитанных сообщений

* `- (void)threads:(Threads *)threads didReceiveError:(NSError *)error` - получение ошибок в работе `Threads`

* `- (void)threads:(Threads *)threads didReceiveFullMessages:(NSArray<PushNotificationMessage *> *)messages` - получение full-сообщений от библиотеки `MFMSPushLite`

* `- (id<PushServerApiConfigDataSource>)threads:(Threads *)threads configurePushServerApiFor:(MFMSPushLite *)mfmsPushLite` - задание кастомнной конфигурации библиотеки `MFMSPushLite`
