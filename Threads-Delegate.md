* `- (void)threads:(Threads *)threads unreadMessagesCount:(NSUInteger)unreadMessagesCount` - receiving the number of unread messages

* `- (void)threads:(Threads *)threads didReceiveError:(NSError *)error` - receiving the errors in `Threads` operation

* `- (void)threads:(Threads *)threads didReceiveFullMessages:(NSArray<PushNotificationMessage *> *)messages` - receiving full-messages from `MFMSPushLite` library 

* `- (id<PushServerApiConfigDataSource>)threads:(Threads *)threads configurePushServerApiFor:(MFMSPushLite *)mfmsPushLite` - setting the custom configuration of `MFMSPushLite` library 

* `- (void)threads:(Threads *)threads didChangeDeviceAddress:(NSString *)deviceAddress;` - notification on deviceAddress change, including on its initial receiving after successful registration of `MFMSPushLite` pushes 