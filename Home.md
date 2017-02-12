Welcome to the DirectionNotifier wiki!

Get direction notifications on ticwatch while google maps navigation is running

This is just a phone app: Go to Settings -> Accessibility and activate the Direction Notifier Service to get direction notifications on your ticwatch while google maps navigation is running. PLEASE NOTE: The google maps notification is not fully synchronized on time with notifications for your ticwatch. The reason for that is to reduce traffic between phone and ticwatch. The functionaltiy of the service can be affected by a newer version of google maps. Technical: AccessibilityService receive event AccessibilityEvent.TYPE_NOTIFICATION_STATE_CHANGED of google maps navigation direction notifications (which are not triggered to be listened by a NotificationListenerService) and creates a new notification that can be pushed by the ticwear comp app. See res/xml/accessibilityservice.xml for more info. There is just one MainActivity which launches the app info page: In future releases there will be a wear app for ticwatch. The mentioned AccessibilityService will communicate with ticwatch to show nice panels on watch so there will be no communication via notification.

![Screenshots](https://www.dropbox.com/s/qwlkvzhu6p3gou2/combi.png?dl=0)


