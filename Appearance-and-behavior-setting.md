Chat appearance and behavior are set by `THRAttributes` fields.

- [History](#user-content-History)
- [Navigation behavior](#user-content-Navigation-behavior)
- [Appearance of navigationBar](#user-content-Appearance-of-navigationBar)
- [Welcome screen (displayed while there are no messages in the chat)](#user-content-Welcome-screen-displayed-while-there-are-no-messages-in-the-chat)
- [Appearance of message input field](#user-content-Appearance-of-message-input-field)
- [Appearance of operator waiting indicator](#user-content-Appearance-of-operator-waiting-indicator)
- [Messages general settings](#user-content-Messages-general-settings)
- [System messages](#user-content-System-messages)
- [Incoming messages](#user-content-Incoming-messages)
- [Outgoing messages](#user-content-Outgoing-messages)
- [Voice messages](#user-content-Voice-messages)
- [Messages search](#user-content-Messages-search)
- [Photos sending in chat](#user-content-Photos-sending-in-chat)
- [File/image viewing](#user-content-Fileimage-viewing)
- [Surveys](#user-content-Опросы)
- [Survey of early termination of request](#user-content-Survey-of-early-termination-of-request)
- [Quick replies](#user-content-Quick-replies)
- [Additional parameters](#user-content-Additional-parameters)

## History
   * `historyLoadingCount` - number of messages loaded from history. By default, 50 messages are loaded

## Navigation behavior
   * `canShowSpecialistInfo` - whether to show operator information screen (opened by tapping the operator avatar).

## Appearance of navigationBar 
 
   * `statusBarStyle` - style of status bar, applied only if chat is full screen integrated `default: UIStatusBarStyleLightContent`
   * `navigationBarVisible` - indicator, defines if the chat header is displayed (hidden by default)
   * `attributes.showCloseButton` - indicator, defines if the chat closing button is hidden
   * `navigationBarTitleFont` - font of the main text in the chat header
   * `navigationBarTitleColor` - color of the main text in the chat header
   * `navigationBarSubtitleFont` - font of a subtitle in chat header
   * `navigationBarSubtitleColor` - color of a subtitle in chat header
   * `chatStateNotConnectedTitle` - title of chat if there is no connection, “Contact center” by default
   * `chatStateReadyTitle` - title of ready-to-operation chat, "Contact center" by default
   * `navigationBarSubtitleShowOrgUnit` - whether to show an agent unit, turned off by default

## Welcome screen (displayed while there are no messages in the chat)

   * `helloTitle` - title, short text with large font
   * `helloDescription` - subtitle, longer text with smaller font
   * `backgroundColor` - chat background color
   * `placeholderImage` - image on empty screen
   * `placeholderTitleColor` - color of the main text on empty screen
   * `placeholderSubtitleColor` - color of description on empty screen
   * `placeholderTitleFont` - font of the main text on empty screen
   * `placeholderSubtitleFont` - font of description on empty screen

## Appearance of message input field

   * `attachButtonColor` - main color of file sending button
   * `attachButtonHighlightColor` - color of pressed file sending button
   * `sendButtonColor` - main color of message sending
   * `sendButtonHighlightColor` - color of pressed message sending button
   * `sendButtonDisabledColor` - color of disabled message sending button
   * `sendButtonFont` - message sending button font
   * `myMessageFont` - entered message text font
   * `toolbarTintColor` - color of elements lighting in quoted message 
   * `toolbarQuotedMessageAuthorFont` - font for the author’s name in quoted message 
   * `toolbarQuotedMessageFont` - quoted message text font
   * `toolbarQuotedMessageAuthorColor` - color for author name in quoted message 
   * `toolbarQuotedMessageColor` - quoted message text color

## Appearance of operator waiting indicator

   * `waitingSpecialistSpinnerColor` - color of loading indicator
   * `waitingSpecialistBgColor` - background color of loading indicator
   * `waitingSpecialistBorderColor` - borders color of loading indicator
   * `waitingSpecialistBorderWidth` - borders width of loading indicator
   * `showWaitingForSpecialistProgress` - indicator whether to display loading indicator during the search of operator

## Messages general settings

   * `bubbleMessageFont` - messages text font
   * `bubbleTimeFont` - message sending time font
   * `failedMessageFont` - “Message is not sent” warning font
   * `messageHeaderFont` - messages date font
   * `quoteAuthorFont` - quoted message author name font
   * `quoteMessageFont` - quoted message text font
   * `quoteTimeFont` - quoted message time font
   * `quoteFilesizeFont` - quoted file size font
   * `messageBubbleFilledMaskImage` - message mask image (png-file, filled bubble with transparent background)
   * `messageBubbleStrokedMaskImage` - message mask image (png-file, stroked bubble with transparent background)
   * `emptyImageColor` - non-loaded image color
   * `commonMessageAvatarSize` - non-system message avatar size in pt.
   * `timeAndStatusBackgroundColor` - color of status background and time on messages with an image

## System messages

   * `systemMessageAvatarSize` - system message avatar size
   * `specialisConnectTitleFont` - font of a text with a name of connected operator
   * `specialisConnectSubtitleFont` - font of additional text under operator name (“joined the dialogue”)
   * `specialisConnectTitleColor` - color of a text with a name of connected operator
   * `specialisConnectSubtitleColor` - color of additional text under operator name (“joined the dialogue”)
   * `typingText` - text, for typing indicator (if text is not set, the regular chat animated view is displayed)
   * `typingTextFont` - typing text font
   * `typingTextColor` - typing text color
   * `scheduleIcon` - “Chat is unavailable” system message icon
   * `scheduleAlertColor` - “Chat is unavailable” system message text color
   * `scheduleAlertFont` - “Chat is unavailable” system message text font

## Incoming messages

   * `incomingBubbleStroked` - (BOOL) whether the incoming message background to be stroked
   * `incomingBubbleColor` - incoming message background/stroke color
   * `incomingBubbleTextColor` - incoming message text color
   * `incomingTimeColor` - incoming message sending time color
   * `showIncomingAvatar` - whether to show specialist avatar in incoming messages
   * `incomingQuoteSeparatorColor` - color of vertical separator in incoming message with a quote
   * `incomingQuoteAuthorColor` - color of author name in incoming message with a quote
   * `incomingQuoteMessageColor` - color of text in incoming message with a quote
   * `incomingQuoteTimeColor` - color of sending time in incoming message with a quote
   * `incomingQuoteFilesizeColor` - color of file size in incoming message with a quote
   * `incomingFileIconTintColor` - color of file icon in incoming message 
   * `incomingFileIconBgColor` - background of file indicator icon in incoming message
   * `incomingMediaTimeColor` - color of sending time in incoming message with an image
   * `incomingBubbleLinkColor` - links color

## Outgoing messages

   * `failedBubbleStroked` - (BOOL) whether the unsent message background to be stroked
   * `failedBubbleColor` - unsent message background/stroke color
   * `outgoingBubbleStroked` - (BOOL) whether the sent message background to be stroked
   * `outgoingBubbleColor` - sent message background/stroke color
   * `outgoingBubbleTextColor` - sent message text color
   * `outgoingTimeColor` - outgoing message sending time color
   * `outgoingPendingStatusColor`, `outgoingDeliveredStatusColor`, `outgoingReadStatusColor` - colors of icons of message sending statuses
   * `avatarPlaceholderImage` - placeholder for non-existent avatars
   * `outgoingQuoteSeparatorColor` - color of separator in outgoing message with a quote
   * `outgoingQuoteAuthorColor` - color of avatar name in outgoing message with a quote
   * `outgoingQuoteMessageColor` - color of quote text in outgoing message 
   * `outgoingQuoteTimeColor` - quoted outgoing message sending time color
   * `outgoingQuoteFilesizeColor` - color of file size in quoted outgoing message
   * `outgoingMediaTimeColor` - color of sending time of outgoing message with an image
   * `outgoingMediaPendingStatusColor`, `outgoingMediaDeliveredStatusColor`, `outgoingMediaReadStatusColor` - colors of icons of status icons of messages sending with an image
   * `outgoingBubbleLinkColor` - links color

## Voice messages

   * `voiceMessageRecordButtonImage` - record button icon
   * `voiceMessageSendButtonImage` - voice message sending button icon
   * `voiceMessageRecordSendButtonColor` - voice message recording/sending icon color
   * `voiceMessagePlayImage` - play button icon
   * `voiceMessagePauseImage` - pause button icon
   * `incomingVoiceMessagePlayPauseColor` - incoming message play/pause button color
   * `outgoingVoiceMessagePlayPauseColor` - outgoing message play/pause button color
   * `previewVoiceMessagePlayPauseColor` - message preview play/pause button color
   * `incomingVoiceMessageProgressColor` - color of read message part of incoming message
   * `outgoingVoiceMessageProgressColor` - color of read message part of outgoing message
   * `previewVoiceMessageProgressColor` - color of read message part of message preview

## Messages search

   * `searchScopeBarTintColor` - color of scopeBar lighting of messages search screen (search modes switching – message, image, files)
   * `searchBarTextColor` - text color in search bar
   * `searchBarTintColor` - carriage color in search bar
   * `searchScopeBarFont` - text font in scopeBar
   * `searchBarTextFont` - text font in search bar
   * `clearSearchIcon` - icon for “Clear” button in search bar
   * `findedMessageHeaderTextColor` - text color in search results table header
   * `findedMessageHeaderBackgroundColor` - background of search results table header
   * `findedMessageHeaderTextFont` - text font in search results table header
   * `findMoreMessageTextColor` - text color of “Find more” button in search
   * `findMoreMessageTextFont` - text font of “Find more” button in search
   * `searchMessageAuthorTextColor` - found message author name color
   * `searchMessageTextColor` - found message text color
   * `searchMessageDateTextColor` - found message sending date color
   * `searchMessageFileTextColor` - found message file name color
   * `searchMessageMatchTextColor` - color of search request “match” in a found message text (if the search request is “Hel”, the substring “Hel” is highlighted in the message with text “Hello” with this color)
   * `searchMessageAuthorTextFont` - found message author name font
   * `searchMessageTextFont` - found message text font
   * `searchMessageDateTextFont` - found message sending date font
   * `searchMessageFileTextFont` - шfound message file name font
   * `searchMessageMatchTextFont` - font of search request “match” in a found message text 

## Photos sending in chat

   * `photoPickerSelfieEnabled` - whether the “make a selfie” function is enabled in attachment menu
   * `photoPickerToolbarTintColor` - color of “Send” and “Cancel” buttons on photos and albums selection screens
   * `photoPickerToolbarButtonFont` - font of “Send” and “Cancel” buttons text on photos and albums selection screens
   * `photoPickerCheckmarkIcon` - icon for photo checked for sending
   * `photoPickerEmptyCheckmarkIcon` - icon for photo unchecked for sending
   * `photoPickerSheetTextColor` - font color in pickerSheet with photos list
   * `photoPickerSheetTextFont` - font in pickerSheet with photos list

## File/image viewing

   * `fileViewerNavBarBackgroundColor` - navigation bar color on files/images viewing screen 
   * `fileViewerNavBarTintColor` - navigation bar controls color
   * `fileViewerBackgroundColor` - background color
   * `fileViewerTitleColor` - title color 
   * `fileViewerTitleFont` - title font

## Surveys

   * `surveyTextColor` - survey main text color
   * `surveyTextFont` - survey main text font
   * `surveyCompletionColor` - survey completion text color
   * `surveyCompletionFont` - survey completion text font
   * `surveyCompletionDelay` - зsurvey completion delay in milliseconds, within which the evaluation can be changed. By default, 3,000.
   * `iconStarRatingEmty` - empty rating icon – send as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconStarRatingFull` - full rating icon – send as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `starRatingColorEnabled` - survey full rating icon color
   * `starRatingColorDisabled` - survey empty rating icon color
   * `starRatingColorCompleted` - completed survey rating icon color
   * `iconLikeEmpty` - icon of non-selected positive response of binary survey – send as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconLikeFull` - icon of selected positive response of binary survey – send as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconDislikeEmpty` - icon of non-selected negative response of binary survey – send as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `iconDislikeFull` - icon of selected negative response of binary survey – send as template `imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate`
   * `likeRatingColorEnabled` - color of selected icon of reply to binary survey
   * `likeRatingColorDisabled` - color of non-selected icon of reply to binary survey
   * `likeRatingColorCompleted` - color of icon of selected reply to completed binary survey
   * `likeLabelOnStarColor` - text color on completed survey icon
   * `likeLabelUnderStarColor` - text color under completed survey icon

## Survey of early termination of request

   * `closeThreadSurveyText` - request text
   * `closeThreadSurveyAnswerClose` - text of reply, closing a request
   * `closeThreadSurveyAnswerContinue` - text of reply, continuing a request

## Quick replies

   * `quickRepliesBlockInput` - whether to block the input field if there are quick replies
   * `quickReplyFont` - quick replies text font
   * `quickReplyBorderCornerRadius` - corner radius 
   * `quickReplyBorderColor` - border color
   * `quickReplyBackgroundColor` - background color
   * `quickReplyTextColor` - text color
   * `quickReplyBackgroundColorHighlighted` - background color when clicked
   * `quickReplyTextColorHighLighted` - text color when clicked


## Additional parameters

   * `canShowSpecialistInfo` - whether it is possible to open a screen with operator information
   * `navigationBarVisible` - header (navigation bar) visibility
   * `canShowDebugScreen` - whether the debug screen viewing is allowed
   * `customHTTPHeadersForDataStore` - set of custom HTTP headers for datastore
   * `historyLoadingCount` - number of messages loading at history request
   * `refreshColor` - messages loading indicator color
