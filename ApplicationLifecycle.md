# Application lifecycle

_This page is work in progress. Feel free to contribute._

This is an attempt to describe the current lifecycle of the K-9 Mail application and it's components. The goal is to point out the drawbacks of the current solution and propose changes to improve the situation.

You might want to read:

* [Application Fundamentals](http://developer.android.com/guide/topics/fundamentals.html)
* [Activities](http://developer.android.com/guide/topics/fundamentals/activities.html)
* [Services](http://developer.android.com/guide/topics/fundamentals/services.html)
* [Processes and Threads](http://developer.android.com/guide/topics/fundamentals/processes-and-threads.html)

## Application

Every time the K-9 Mail process is started a [K9](https://github.com/k9mail/k-9/blob/master/src/com/fsck/k9/K9.java) instance is created (subclass of [Application](http://developer.android.com/reference/android/app/Application.html)) and initialized using the onCreate() method.

Events that can trigger a process creation:

* Manual start of the application (e.g. via the launcher app)
* Intent that invokes a K-9 Mail activity (e.g. compose new message, search)
* BOOT_COMPLETED broadcast intent
* DEVICE_STORAGE_LOW broadcast intent
* DEVICE_STORAGE_OK broadcast intent
* CONNECTIVITY_CHANGE broadcast intent
* BACKGROUND_DATA_SETTING_CHANGED broadcast intent
* SYNC_CONN_STATUS_CHANGED broadcast intent
* MEDIA_MOUNTED broadcast intent
* remote control intent is sent by another application
* AttachmentProvider is used by another application
* MessageProvider is used by another application

### Drawbacks
Currently this is quite expensive as we open the database to read the global settings, check whether some services should be enabled or not, and register some broadcast receivers if necessary. This has the potential to cause long waits before the requested activity is shown. Though most of the time the process will already have been created (because of the BOOT_COMPLETED intent) when an activity is requested to be displayed for the first time.


## MailService

...

## PollService

...

## PushService

...

## RemoteControlService

...

## SleepService

...

## CoreReceiver

...

## BootReceiver

...

## RemoteControlReceiver

...

## AccountReceiver

Currently not used. Seems to be intended as part of the remote control interface.

## ShutdownReceiver

...

## StorageGoneReceiver

...

## StorageReceiver

...


