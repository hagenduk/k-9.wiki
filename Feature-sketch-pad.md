This is a page intended for developers to sketch and discuss ideas for new features or improvements.

# State and error reporting

**Purpose:** Report all kinds of errors, exceptional states, progress, and pending actions to the user.

**Errors to report:**

* Login problems
* SSL/TLS certificate errors
* Failing commands (e.g. tried to move a message that was deleted by another client)
* Caught unexpected exceptions (don't notify, but store for "status" activity)?

**Exceptional states:**

* No network connection but network operation requested (push activated, automatic poll overdue, manual poll requested)
* Mail stored on SD card but SD card not available

**Progress:**

* Message synchronization progress
* Message sending progress
* Uploading (e.g. a draft) progress
* Pending actions
* Compacting account

**UI elements:**

* Notification in the Android status bar (opens "status" activity)
* "Status" activity
  * Show current and past errors
  * Some errors require user interaction (e.g. accept new SSL/TLS certificate) -> Tap on entry to start?
  * Button to send errors with stack traces per email
  * Show pending actions (button to cancel them)
  * Filter list by type


# New setup wizard

See [issue 2331](https://code.google.com/p/k9mail/issues/detail?id=2331)

# Full MIME message storage

Needs a new database structure. Is a requirement for S/MIME and PGP/MIME.

# S/MIME Support

# PGP/Mime Support

# Tablet UI

# Content-based message filtering

# Exchange ActiveSync implementation

# On-device security 

* Application locked by master password
* Password-locked accounts
* Encrypted databases

# Saved searches / "Virtual folders"

# Threading