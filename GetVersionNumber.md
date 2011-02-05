#Find out version number

# Introduction

For [bug reports](http://code.google.com/p/k9mail/issues/list) it's important for the developers to know which version of K-9 Mail you're using. This is especially true if you attach [debug logs](LoggingErrors), since these tell us in which line of the source code the error occured. And because we're continually working on improving K-9 Mail these line numbers change frequently.

Follow the instructions below to find out the exact version number of the K-9 Mail you're running.

# Details

There are at least two ways to find out the K-9 Mail version number. You can check the about box of the application or you can use the application management tool of Android.


## About Box

0. Start K-9 Mail
0. Go to the accounts screen
0. Press the menu button and hit _"About"_
0. The K-9 Mail version is shown in the second line


## Settings / Manage applications (deprecated) 

As of version 3.112 this method reveals the build number, not the K-9 Mail version number. It's a 5-digit number, e.g. 10013, that's unrelated to the version number.

0. Go to _"Settings"_ in Android
0. Choose _"Applications"_, then _"Manage applications"_
0. Look for _K-9 Mail_ and press that list item
0. The version is shown as 4-digit number below the application name. If you see e.g. 2403 this means you're running K-9 Mail version 2.403.

**Note:** If you built your own version of K-9 Mail from the Repository please include the revision number in your bug report.