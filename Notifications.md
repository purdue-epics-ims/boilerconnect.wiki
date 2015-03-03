![Database Mapping](https://fbcdn-sphotos-d-a.akamaihd.net/hphotos-ak-xfp1/t31.0-8/10828162_910549102310097_1086319366762914319_o.jpg)

The image above is the relational diagram of the Notification system we are implementing this semester.  Notifications are system messages sent to users alerting them about events, like a new user joining an organization or a new job request waiting for acceptance.  The purpose of this system is to make it easier for the end user to see updates to the system.  The system consists of two main components: the notification template and the notification

### NotificationTemplate
This model is a template for a system message.  There are a finite number of NotificationTemplates in the system and more are only added when there are new features that need to notify users.

### Notification
Notification objects are essentially NotificationTemplates that have been filled out and assigned to a user.  While there is only 1 NotificationTemplate per kind of message in the system, there are many Notifications for every time a user receives an update.  Notifications also have optional relations to Jobs and Organizations so that if the type of Notification is talking about updates for a specific Job or Organization, it can be linked.