* `- (void)threads:(Threads *)threads unreadMessagesCount:(NSUInteger)unreadMessagesCount` - получение количества непрочитанных сообщений

* `- (void)threads:(Threads *)threads didReceiveError:(NSError *)error` - получение ошибок в работе `Threads`

* `- (void)threads:(Threads *)threads didReceiveFullMessages:(NSArray<PushNotificationMessage *> *)messages` - получение full-сообщений от библиотеки `MFMSPushLite`

* `- (id<PushServerApiConfigDataSource>)threads:(Threads *)threads configurePushServerApiFor:(MFMSPushLite *)mfmsPushLite` - задание кастомнной конфигурации библиотеки `MFMSPushLite`

* `- (void)threads:(Threads *)threads didChangeDeviceAddress:(NSString *)deviceAddress;` - оповещение об изменении deviceAddress, в том числе при первом его получени после успешной регистрации пушей `MFMSPushLite`