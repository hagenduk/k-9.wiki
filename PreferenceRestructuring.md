# Preference Restructuring  #

# Current (3.0)  #

## Preferences  ##
 * *Global Preferences* `Section`
  * Language `Spinner`
  * Theme `Spinner`
  * *Font size* `PreferenceScreen` _Configure font size_
   * *Account list* `Section`
    * Account name `Spinner`
    * Account description `Spinner`
   * *Folder list* `Section`
    * Folder name `Spinner`
    * Folder status `Spinner`
   * *Message list* `Section`
    * Message subject `Spinner`
    * Message sender `Spinner`
    * Message date `Spinner`
   * *Message view* `Section`
    * Message sender `Spinner`
    * Message receiver (To) `Spinner`
    * Message receiver (CC) `Spinner`
    * Additional headers `Spinner`
    * Message subject `Spinner`
    * Message time `Spinner`
    * Message date `Spinner`
    * Message content `Spinner`
  * Date format `Spinner`
  * Animation `CheckBox` _Use gaudy visual effects_
  * Gestures `CheckBox` _Accept gesture control_
  * Manage "Back" button `CheckBox` _Make "Back" always go up a level_
  * Integrated Inbox on start `CheckBox` _Show Integrated Inbox after startup_
 * *Account List* `Section`
  * Show account size `CheckBox` _Turn off for faster display_
  * Count search results `CheckBox` _Turn off for faster display_
 * *Message Lists* `Section`
  * Touch-friendly view `CheckBox` _Roomier list items with message previews_
  * Message stars `CheckBox` _Stars indicate flagged messages_
  * Multi-select checkboxes `CheckBox` _Always show multi-select checkboxes_
 * *Messages* `Section`
  * Fixed-width fonts `CheckBox` _Use a fixed-width font when showing plain-text messages_
  * Return to list after delete `CheckBox` _Return to message list after message deletion_
 * *Sync* `Section`
  * Background sync `Spinner`
 * *Miscellaneous* `Section`
  * Use Gallery bug work-around `CheckBox` _Show buttons to add image/video attachments (to work around a Gallery-_
 * *Debugging* `Section`
  * Enable debug logging `CheckBox` _Log extra diagnostic information_
  * Log sensitive information `CheckBox` _May show passwords in logs_

## Account settings `(wrong title: General settings)`  ##

 * *General settings* `Section`
  * Account name `Spinner`
  * Default account `CheckBox` _Send mail from this account by default_
 * *Listing messages* `Section`
  * Number of messages to- `Spinner`
  * Account color `ColorPicker` _Choose the color of the account used in folder and account list_
  * Notification LED color `ColorPicker` _Choose the color your phone LED should blink for this account_
 * *Viewing messages* `Section`
  * Scroll navigation buttons `Spinner`
  * Enable move buttons `CheckBox` _Show the Archive, Move, and Spam buttons_
  * Scroll move buttons `Spinner`
 * *Syncing folders* `Section`
  * Folder poll check frequen- `Spinner`
  * Sync messages from `Spinner`
  * Automatically download `Spinner`
  * Folders to check with poll `Spinner`
  * Folders to check with push `Spinner`
  * When I delete a message `Spinner`
  * Expunge messages `Spinner`
  * Sync remote deletions `CheckBox`
  * *Incoming server* `PreferenceScreen` _Configure the incoming mail server_
   * Username `EditText`
   * Password `EditText`
   * IMAP server `EditText`
   * Security type `Spinner`
   * Authentication type `Spinner`
   * Port `EditText`
   * IMAP path prefix `EditText`
   * Archive folder name `FolderSelect`
   * Drafts folder name `FolderSelect`
   * Sent folder name `FolderSelect`
   * Spam folder name `FolderSelect`
   * Trash folder name `FolderSelect`
   * Outbox folder name `EditText`
   * Show only subscribed folders `CheckBox`
   * Use compression on network: `CheckBox` _[ ] Mobile [ ] Wi-Fi [ ] Other_
   * Save all headers locally `CheckBox`
   * Poll when connecting for push `CheckBox`
   * Refresh IDLE connection `Spinner`
   * Max folders to check with push `Spinner`
 * *Folders* `Section`
  * *Auto-expand folder* `FolderSelect`
  * Folders to display `Spinner`
  * Move/copy destination fol- `Spinner`
  * Folders to search `Spinner`
 * *Writing messages* `Section`
  * *Composition defaults* `PreferenceScreen` _Set your default From, Bcc and signature_
   * Your name `EditText`
   * Your email address `EditText`
   * Bcc all mssages to `EditText`
   * Use Signature `CheckBox`
   * Signature position `RadioGroup`
  * *Manage identities* `ManageIdentities` _Set up alternate 'From' addresses and signatures_
   * Identity description `EditText`
   * Your name `EditText`
   * Email address `EditText`
   * Reply-to adddress `EditText`
   * Use Signature `CheckBox`
  * *Outgoing server* `PreferenceScreen` _Configure the outgoing mail (SMTP) server_
   * SMTP server `EditText`
   * Security type `Spinner`
   * Port `EditText`
   * Require sign-in `CheckBox`
   * Authentication type `Spinner`
   * Username `EditText`
   * Password `EditText`
  * Quote prefix `Spinner`
 * *Cryptography* `Section`
  * OpenPGP Provider `Spinner`
  * Auto-sign `CheckBox`
 * *Notifications* `Section`
  * New mail notifications `CheckBox` _Notify in status bar when mail arrives_
  * Notify for mail I sent `CheckBox` _Notify even for mail sent from an account identity_
  * New mail ringtone `Spinner`
  * Vibrate `CheckBox` _Vibrate when mail arrives_
  * Vibrate patterns `Spinner`
  * Number of Vibrates `Dialog`
  * Sync notifications `CheckBox` _Notify in status bar while mail is checked_
  * Notification opens unrea- `CheckBox`

## Folder settings  ##

 * *FOLDER NAME* `Section`
  * Show in top group `CheckBox` _Show near the top of the folder list_
  * Folder display class `Spinner`
  * Folder sync class `Spinner`
  * Folder push class `Spinner`
  * Integrate `CheckBox` _Unread messages are shown in Integrated Inbox_

# Planned  #

## Preferences  ##

## Account settings  ##

## Folder settings  ##

# Suggestions  #

I'd like to move
 * *Viewing messages* `Section`
  * Scroll navigation buttons `Spinner`
  * Enable move buttons `CheckBox` _Show the Archive, Move, and Spam buttons_
  * Scroll move buttons `Spinner`
into the Preferences. I see little use in setting those per account. A user who wants a particular interface will want that for all email accounts. They likely also would benefit from better names/descriptions and should be grouped into a section with other interface-defining preferences. -- thialfihar
  This might confuse users who only have POP3 accounts. -- cketti

----

It'd be nice to have
   * Archive folder name `FolderSelect`
   * Drafts folder name `FolderSelect`
   * Sent folder name `FolderSelect`
   * Spam folder name `FolderSelect`
   * Trash folder name `FolderSelect`
   * Outbox folder name `EditText`
directly in *Account settings*. If that is problematic for some reason (POP/IMAP differences or somesuch), then perhaps "Incoming server" should get a better name and indicate somehow that the folder mapping can be found there. -- thialfihar

----

We could create a dedicated *Notification settings* `PreferenceScreen` to gather all notification related settings and make it reference from:
 * *Preferences*:
  * *Notification* `Section`
   * Notification settings `PreferenceScreen` _Configure global notification settings_

 * *Account settings*:
  * *Notification* `Section`
   * Enable account specific settings `CheckBox` _Override global notification settings_
   * Notification settings `PreferenceScreen` _Configure account specific notification settings_

That would require additional work in order to make notification settings independent of the "notification aware object" while not duplicating code.
Doing so would help users willing to use the same notification settings for several accounts -- fiouzy
  +1 -- cketti