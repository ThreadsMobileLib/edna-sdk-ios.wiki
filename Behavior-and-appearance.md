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
* `[Threads setHelloTitle:@"Title”]` - title, short text of the large font
* `[Threads setHelloDescription:@”Subtitle”]` - subtitle, longer text of the smaller font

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
   * `shouldAnimateShowNavigation` - show animation of chat opening (full screen)
   * `shouldAnimatePopNavigation` - show animation of chat closing (full screen)

#### Appearance of navigationBar  
   * `statusBarStyle` - style of status bar, used only in a full screen mode `default: UIStatusBarStyleLightContent`
   * `navigationBarVisible` - пnavigation bar visibility (hidden by default)
   * `navigationBarBackgroundColor` - the background color of the navigation bar
   * `navigationBarTintColor` - the color of font and icons in the navigation bar
   * `navigationBarItemFont` - the font in the buttons in the navigation bar
   * `navigationBarTitleFont` - the font of the title in the navigation bar
   * `navigationBarSubtitleFont` - the font of the subtitle in the navigation bar
   * `chatStateNotConnectedTitle` - chat title in case of disconnection, by default "Contact center"
   * `chatStateReadyTitle` - chat title when ready to work, by default "Contact center"
   * `navigationBarSubtitleShowOrgUnit` - show agent department, by default disabled

#### Appearance of placeholder (displayed when no messages in chat)
   * `backgroundColor` - background color of the chat
   * `placeholderImage` - the image on the placeholder
   * `placeholderTitleColor` - the color of the title
   * `placeholderSubtitleColor` - the color of the subtitle
   * `placeholderTitleFont` - the font of the title
   * `placeholderSubtitleFont` - the font of the subtitle

#### Appearance of the input field
   * `attachButtonColor` - the title of the send file button
   * `attachButtonHighlightColor` - the color of the pressed send file button
   * `sendButtonColor` - оthe main color of the send button
   * `sendButtonHighlightColor` - the color of the pressed send button
   * `sendButtonDisabledColor` - the color of the inactive send button
   * `sendButtonFont` - the font of the send button
   * `myMessageFont` - the font of typed message
   * `toolbarTintColor` - the color of the background of elements in the quoted message 
   * `toolbarQuotedMessageAuthorFont` - the font of author’s name in the quoted message
   * `toolbarQuotedMessageFont` - the font of the text of the quoted message
   * `toolbarQuotedMessageAuthorColor` - the color of author’s name in the quoted message 
   * `toolbarQuotedMessageColor` - the color of the text of the quoted message

#### Appearance of the waiting for operator indicator
   * `waitingSpecialistSpinnerColor` - the color of the indicator
   * `waitingSpecialistBgColor` - the background color of the indicator
   * `waitingSpecialistBorderColor` - the border color of the indicator
   * `waitingSpecialistBorderWidth` - the border width of the indicator
   * `showWaitingForSpecialistProgress` - show the indicator while searching for operator

#### General message settings

   * `bubbleMessageFont` -  the message font
   * `bubbleTimeFont` - the font of the message sending timestamp
   * `failedMessageFont` – the font of the warning "Message not sent"
   * `messageHeaderFont` - the font of the message date
   * `quoteAuthorFont` - the font of quoted message author’s name
   * `quoteMessageFont` - font of quoted message
   * `quoteTimeFont` - the font of quoted message time
   * `quoteFilesizeFont` - the font of the quoted file size
   * `messageBubbleFilledMaskImage` - the image of the message mask (png-file, filled bubble with transparent background)
   * `messageBubbleStrokedMaskImage` - the image of the message mask (png-file, outline of the bubble with transparent background)
   * `emptyImageColor` - the color of an unloaded image
   * `commonMessageAvatarSize` - the avatar size of non-system notifications in pt.
   * `timeAndStatusBackgroundColor` - the color of status background and time of the messages containing image

#### System notifications
   * `systemMessageAvatarSize` - the avatar size of system notifications
   * `specialisConnectTitleFont` - the font of the name of a connected operator
   * `specialisConnectSubtitleFont` - the font of the additional text below operator’s name ("joined the chat")
   * `specialisConnectTitleColor` - the color of the name of connected operator
   * `specialisConnectSubtitleColor` - the color of the additional text below operator’s name ("joined the chat")
   * `typingText` – text to show typing (if not set, the standard animated view will be displayed)
   * `typingTextFont` - the font of typing text
   * `typingTextColor` - the color of typing text
   * `scheduleIcon` – the icon of the system notification “Chat is unavailable"
   * `scheduleAlertColor` – the icon of the system notification “Chat is unavailable"
   * `scheduleAlertFont` - the font of the system notification “Chat is unavailable"

#### Incoming messages
   * `incomingBubbleStroked` - (BOOL) should the background of the incoming message be an outline
   * `incomingBubbleColor` - the color of background/outline of an incoming message
   * `incomingBubbleTextColor` - the color of text of incoming message
   * `incomingTimeColor` - the color of time of incoming message
   * `showIncomingAvatar` - whether to show the avatar of an operator in incoming messages
   * `incomingQuoteSeparatorColor` - the color of a vertical line in the incoming message with quote
   * `incomingQuoteAuthorColor` - the color of a author’s name in the incoming message with quote
   * `incomingQuoteMessageColor` - the color of text of the incoming message with quote
   * `incomingQuoteTimeColor` - the color of the time of sending of the incoming message with quote
   * `incomingQuoteFilesizeColor` - the color of file size in the incoming message with quote
   * `incomingFileIconTintColor` - the color of an icon in the incoming message
   * `incomingFileIconBgColor` - the background of the indicator of file loading in the incoming message with image
   * `incomingMediaTimeColor` - цthe color of the time of sending of incoming message with image
   * `incomingBubbleLinkColor` – the color of links

#### Outgoing messages
   * `failedBubbleStroked` - (BOOL) should the background of unsent message be an outline
   * `failedBubbleColor` - the color of background/outline of an unsent message
   * `outgoingBubbleStroked` - (BOOL) should the background of a sent message be an outline
   * `outgoingBubbleColor` - the color of background/outline of a sent message
   * `outgoingBubbleTextColor` - the color of the text of a sent message
   * `outgoingTimeColor` - цthe color of the time of a sent message
   * `outgoingPendingStatusColor`, `outgoingDeliveredStatusColor`, `outgoingReadStatusColor` - the color of icons showing statuses of message delivery
   * `avatarPlaceholderImage` - the placeholder for non-existing avatars
   * `outgoingQuoteSeparatorColor` - the color of a delimiter in an outgoing message containing a quote
   * `outgoingQuoteAuthorColor` - the color of author’s name of an outgoing message containing a quote
   * `outgoingQuoteMessageColor` - the color of text of a quote in an outgoing message 
   * `outgoingQuoteTimeColor` - the color of time of sending of quoted outgoing message
   * `outgoingQuoteFilesizeColor` - the color of file size in a quoted outgoing message
   * `outgoingMediaTimeColor` - the color of time of sending of outgoing message with an image
   * `outgoingMediaPendingStatusColor`, `outgoingMediaDeliveredStatusColor`, `outgoingMediaReadStatusColor` - the color of icons showing delivery statuses of a message containing image
   * `outgoingBubbleLinkColor` - the color of links

#### Message search
   * `searchScopeBarTintColor` - the color of the highlight of the scopeBar of the message search screen (switching if search modes - messages, images, files)
   * `searchBarTextColor` - the color of text inside the input field
   * `searchBarTintColor` - the color of carriage in the search bar
   * `searchScopeBarFont` - the font of text in the scopeBar
   * `searchBarTextFont` - the font of the text in the search bar
   * `clearSearchIcon` - the icon of the button "Clear" in the search bar
   * `findedMessageHeaderTextColor` - the color of the text in the header of the search result table
   * `findedMessageHeaderBackgroundColor` - the background of the header of the search result table
   * `findedMessageHeaderTextFont` - the font of the header of the search result table
   * `findMoreMessageTextColor` - the color of text in the button "Find more" in the search bar
   * `findMoreMessageTextFont` - the font of text in the button "Find more" in the search bar
   * `searchMessageAuthorTextColor` - the color of author’s name of a found message
   * `searchMessageTextColor` - the color of text of a found message
   * `searchMessageDateTextColor` - the color of date of sending of a found message
   * `searchMessageFileTextColor` - the color of file name in a found message
   * `searchMessageMatchTextColor` - the color of a matching text in a found message (if a search request is “Hel”, the text “Hel” will be highlighted in the string “Hello” of a found message)
   * `searchMessageAuthorTextFont` - the font of author’s name of a found message
   * `searchMessageTextFont` – the font of the text of a found message
   * `searchMessageDateTextFont` – the font of a date of sending of found message
   * `searchMessageFileTextFont` – the font of a file name in a found message
   * `searchMessageMatchTextFont` – the font of matching text in a found message 

#### Sending photos to chat
   * `photoPickerToolbarTintColor` - the color of buttons "Send" and “Cancel” on the screens of photo and album selection
   * `photoPickerToolbarButtonFont` - the font of buttons "Send" and “Cancel” on the screens of photo and album selection
   * `photoPickerCheckmarkIcon` - the icon of the photo marked for sending
   * `photoPickerEmptyCheckmarkIcon` - the icon of the photo unmarked for sending
   * `photoPickerSheetTextColor` - the text color of pickerSheet with list of photos
   * `photoPickerSheetTextFont` - the font of pickerSheet with list of photos

#### View files and media
   * `fileViewerNavBarBackgroundColor` - the color of the navigation bar on the screen of media and files view
   * `fileViewerNavBarTintColor` - the color of navigation bar controllers
   * `fileViewerBackgroundColor` – background color
   * `fileViewerTitleColor` – title color
   * `fileViewerTitleFont` – title font

#### Surveys
   * `surveyTextColor` - the color of the main text of a survey
   * `surveyTextFont` - the font of the main text of a survey
   * `surveyCompletionColor` - the color of the text of survey ending
   * `surveyCompletionFont` - the font of the text of survey ending
   * `iconStarRatingEmty` - the icon of the filled rating – pass as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconStarRatingFull` - the icon of the unfilled rating – pass as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `starRatingColorEnabled` -the color of the filled survey icon
   * `starRatingColorDisabled` - the color of the unfilled survey icon
   * `starRatingColorCompleted` – the color of an icon of the finished survey
   * `iconLikeEmpty` - the icon of an unselected positive answer in a binary survey - pass as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconLikeFull` - the icon of a selected positive answer in a binary survey - pass as template  `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconDislikeEmpty` - the icon of an unselected negative answer in a binary survey - pass as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconDislikeFull` - the icon of a selected negative answer in a binary survey - pass as template  `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `likeRatingColorEnabled` - the color of a selected icon of an answer to the binary survey
   * `likeRatingColorDisabled` - the color of an unselected icon of an answer to the binary survey
   * `likeRatingColorCompleted` - the color of icon of the selected answer of the finished survey
   * `likeLabelOnStarColor` - the color of the text inside the icon of the finished survey
   * `likeLabelUnderStarColor` - the color of the text below the icon of the finished survey

#### Request to close the chat
   * `closeThreadSurveyText` - the text of the request
   * `closeThreadSurveyAnswerClose` - the text of an answer closing the chat
   * `closeThreadSurveyAnswerContinue` - the text of an answer continuing the chat

#### Additional parameters
   * `canShowSpecialistInfo` - can operator information be viewed
   * `navigationBarVisible` - navigation bar visibility
   * `canShowDebugScreen` - рcan the debug-screen be viewed
   * `customHTTPHeadersForDataStore` - нthe set of HTTP-headers for a datastore
   * `historyLoadingCount` - the number of messages loaded upon history request
   * `refreshColor` – the color of indicator of message uploading
