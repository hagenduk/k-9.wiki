#Recording a debug log

# Introduction

K-9 Mail has controllable debug logging. Users can activate logging to help diagnosing problems and errors.
 

# Details

## Step 1: Activate Debug Logging in K-9 Mail
At the accounts screen of K-9 Mail press the menu button, choose _"More"_, then choose _"Settings"_. Under the heading _"Debugging"_ check the _"Enable debug logging"_ checkbox. Hit the back button **twice** to save the changes.

If K-9 is crashing, don't worry about about enabling debug logs.

## Step 2: Trigger error
Do whatever causes the problem/error.

## Step 3: Get Debug Log
To fetch the debug log you can either attach the device to your PC and use the tool `adb` from the Android SDK or you can use the application `aLogcat` to display the debug log on the device.

* **Using `adb` (Android SDK)**
  0. Install the [Android SDK](http://developer.android.com/sdk/index.html) if not already installed. Follow these [installation instructions](http://developer.android.com/sdk/installing.html). Step 3 (_Installing the ADT Plugin for Eclipse_) and above can be skipped.
  0. Change to the directory: `/<path to android sdk>/tools/`
  0. Attach your device via USB or fire up the emulator using the command `emulator`. If you're using a hardware device you have to enable _USB debugging_. Go into _"Settings"_, _"Applications"_, _"Development"_, and enable the _"USB debugging"_ option. 
  0. To show the debug log enter the command: `adb logcat k9:V *:S AndroidRuntime:E`
  0. Press Ctrl-C to exit `adb`

* **Using `aLogcat` (from Google Play)**

    0. Make sure your Android version is supported by `aLogCat`. The app **WON'T work with Android 4.1 and newer**. If you have root see here: [CatLog](http://nolanlawson.com/2012/09/02/catlog-jives-with-jelly-bean-goes-open-source/).
    0. Install the application [aLogcat](https://play.google.com/store/apps/details?id=org.jtb.alogcat) via Google Play.
    0. In aLogcat press the menu button and select _"Filter"_. Enter `(k9|AndroidRuntime)`, check `Apply as a regular expression?`, and press _"Okay"_.
    0. Make sure that _"Level"_ is set to _"Verbose"_ (default setting). It's also usually useful to set _"Format"_ to _"Time"_ if logging something that happens over time instead of at some particular moment.

## Step 4: Create an Issue in our Bug Tracker
To be able to fix your problem we need to know about it. Please create a [new issue](https://code.google.com/p/k9mail/issues/entry) in our [bug tracker](https://code.google.com/p/k9mail/issues/list). Attach a copy of the debug log you just created.

It's ok to remove your password from the debug log. Other than that, please give us as much of the log as you possibly can. 

**Important:** Include the exact version number of your installed K-9 Mail in the bug report. Read [[GetVersionNumber]] if you need help on finding out which version of K-9 you're running.