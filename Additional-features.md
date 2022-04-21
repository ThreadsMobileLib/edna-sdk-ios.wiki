- [Debug](#Debug)
  - [Logging](#user-content-Logging)
  - [Debug screen](#user-content-Debug-screen)	
- [ThreadsDelegate](#ThreadsDelegate)
  - [Number of unread messages](#user-content-Number-of-unread-messages)
  - [Error handling](#user-content-Error-handling)
  - [Push-messages of MFMSPushLite](#user-content-Push-messages-of-MFMSPushLite)
- [Threads](#Threads)
  - [Chat opening via push](#user-content-Chat-opening-via-push)
  - [Software sending of messages](#user-content-Software-sending-of-messages)
    - [Text message](#user-content-Text-message)
    - [Image](#user-content-Image)
  - [Using certificates](#user-content-Using-certificates)
    - [Pinning](#user-content-Pinning)
    - [Allow untrusted certificate](#user-content-Allow-untrusted-certificate)

## Debug 
* #### Logging
  * `[Threads threads].isDebugLoggingEnabled = YES` - logging enabling. The logging is disabled by default.
  * `[Threads threads].isSocketAdditionalDebugLoggingEnabled = YES` - Additional logging of socket connection. Applied only with ThreadsGateTransportProtocol


* #### Debug screen
  In some cases the debug mode, providing some helpful information, can be useful. Currently the library can log all incoming push-notifications from the moment of the application start.  
  To activate debug screen the application shall be started with the set attribute:
  - `attributes.navigationBarVisible = YES;`
  - `attributes.canShowDebugScreen = YES;`

## ThreadsDelegate

* #### Number of unread messages
  ```objective-c
  - (void)threads:(Threads *)threads unreadMessagesCount:(NSUInteger)unreadMessagesCount;
  ```
* #### Error handling
  ```objective-c
  - (void)threads:(Threads *)threads didReceiveError:(NSError *)error;
  ```
* #### Push-messages of MFMSPushLite
  Setting custom MFMSPushLite library configuration:
  ```objective-c
  - (id<PushServerApiConfigDataSource>)threads:(Threads *)threads configurePushServerApiFor:(MFMSPushLite *)mfmsPushLite;
  ```
  Obtaining the device address
  ```objective-c
  - (void)threads:(Threads *)threads didChangeDeviceAddress:(NSString *)deviceAddress;
  ```
  Receiving the full messages if you use MFMS push-notifications:
  ```objective-c
  - (void)threads:(Threads *)threads didReceiveFullMessages:(NSArray<PushNotificationMessage *> *)messages;
  ```

## Threads
* #### Chat opening via push
  To check if the application is opened via `Threads` push, use the method `isThreadsOriginPushUserInfo`:
  <details open><summary>Swift</summary>

  ```swift
  extension AppDelegate: UNUserNotificationCenterDelegate {
    
    @available(iOS 10.0, *)
    func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
        // Check for application launched from notification
        if response.actionIdentifier == UNNotificationDefaultActionIdentifier {
            let userInfo = response.notification.request.content.userInfo
            if Threads.threads().isThreadsOriginPushUserInfo(userInfo) {
                // Application launched from Threads notification
            } else {
                // Application launched from other notifications
            }
        }
        completionHandler()
    }
    
  }
  ```
  </details>

  <details><summary>Objective-C</summary>

  ```objective-c
  - (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void(^)(void))completionHandler 
  API_AVAILABLE(ios(10.0)){
    // Check for application launched from notification
    if ([response.actionIdentifier isEqualToString: UNNotificationDefaultActionIdentifier]) {
        NSDictionary *userInfo = response.notification.request.content.userInfo;
        if ([[Threads threads] isThreadsOriginPushUserInfo:userInfo]) {
            // Application launched from Threads notification, show chat
        } else {
            // Application launched from other notifications
        }
    }
    completionHandler();
  }
  ```
  </details>

### Software sending of messages

* #### Text message
  Limit of 4,000 symbols  

  <details open><summary>Swift</summary>

  ```swift
  let text = "Hello, World!"

  Threads.threads().sendMessage(withText: text) { [weak self] (error) in
    if let error = error {
        // handle error
    } else {
        // handle success		
    }
  }
  ```
  </details>

  <details><summary>Objective-C</summary>

  ```objective-c
  NSString *text = @"Hello, World!";

  [[Threads threads] sendMessageWithText:text completion:^(NSError * _Nullable error) {
    if (error) {
        // handle error
    } else {
        // handle success
    }
  }];
  ```
  </details>  

  Usage example: `TextMessageSwiftViewController.swift`, `TextMessageObjcViewController.m`

* #### Image
  Default limit of 30 mb  
  
  <details open><summary>Swift</summary>

  ```swift
  let image = UIImage(named: "helloWorld")

  Threads.threads().sendMessage(with: image) { [weak self] (error) in
	if let error = error {
        // handle error
    } else {
        // handle success		
    }
  }
  ```
  </details>

  <details><summary>Objective-C</summary>

  ```objective-c
  UIImage *image = [UIImage imageNamed:@"helloWorld"];

  [[Threads threads] sendMessageWithImage:image completion:^(NSError * _Nullable error) {
    if (error) {
        // handle error
    } else {
        // handle success
    }
  }];
  ```

  </details>

  Usage example: `PictureMessageSwiftViewController.swift`, `PictureMessageObjcViewController.m`

### Using certificates
* #### Pinning
  * `[Threads threads].attributes.trustedCertificatesList = ""` - Defauls is empty string. Allow to use list of certificates with coma separator on Pinning certificates. Certificates should be included to bandle of app and have encoding DER. If string is empty, then settings `Allow untrusted certificate (allowUntrustedSSLCertificate)` will be ignored.  
  **Example:** `[Threads threads].attributes.trustedCertificatesList = "arm.mobile.chc.dte.cer, arm.mobile2.chc.dte.cer"`

* #### Allow untrusted certificate
  * `[Threads threads].attributes.allowUntrustedSSLCertificate = [YES | NO]` - Default is off. It allows to use untrusted server certificate. If settings `Pinning` is activated, then this settings is ignored.