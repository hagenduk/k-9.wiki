#Frequently Asked Questions (FAQ)

[How do I prevent K-9 Mail from reporting unread messages I already read from my desktop? I'm using POP3.](#anchor1)

[How do I get back to the accounts overview screen?](#anchor2)

[Why can't I move K-9 Mail to the SD card?](#anchor3)

[How do I change my Signature?](#anchor3)

[How can I configure the _Archive_, _Drafts_, _Sent_, _Spam_ and _Trash_ folders? ](#anchor4)

[How can I attach `*.xyz` files? ](#anchor5)

[Why aren't my settings saved?](#anchor6)

[Why does "Mark all messages as read" say that there are messages I can't see?](#anchor7)

[K-9 is taking ages to fetch messages, help!](#anchor8)

[I'm having some trouble with a lot of concurrent connections to my IMAP server ](#anchor9)

[Why K-9 is using so much bandwidth to sync my POP mail?](#anchor10)

[K-9 is crashing, please help!](#anchor11)

[Where is the source code?](#anchor12)

[Why are there no release notes/list of changes for version x?](#anchor13)

[What is the difference between pushing and polling?](#anchor14)

[Why is K-9 telling me, "Syncing disabled"?](#anchor15)

[I added a new folder to the account on the server, but I don't see it in K-9](#anchor16)

### <a name="anchor1"></a> How do I prevent K-9 Mail from reporting unread messages I already read from my desktop? I'm using POP3.

This is a POP3 limitation: that protocol doesn't report/support READ/UNREAD status.
IMAP addresses this limitation.

### <a name="anchor2"></a> How do I get back to the accounts overview screen?

If you see a list of mails inside of a folder and you want to get back to the overview screen, you have to

* Press the menu button
* Select "More"
* Select "Accounts"

### <a name="anchor3"></a> Why can't I move K-9 Mail to the SD card?

Google doesn't let programs installed on SD run as services, which we need to do in order to be able to fetch your mail.

### <a name="anchor3"></a> How do I change my Signature?

Do the following to replace default signature in K-9 with your personal signature for any email account or stop K-9 default signature for that particular account:

Open K-9, select email account in which you wish to create a signature.
Key Sequence: Menu/Settings/Account Settings/Sending Mail/Composition Defaults

In this dialog, you can enter Your Name, Your Email Address, Bcc all messages to, CHECK (or uncheck) USE SIGNATURE, enter your signature using correct syntax of top line of signature with -- followed by a line break, and enter your desired signature. Choose radio button to place Signature position before or after quoted text.

### <a name="anchor4"></a> How can I configure the _Archive_, _Drafts_, _Sent_, _Spam_ and _Trash_ folders? 

"Account settings" (via long click or Menu) > "Folders" ("Incoming server" in pre-3.400 versions)

### <a name="anchor5"></a> How can I attach `*.xyz` files? 

K-9 Mail uses the standard Android way to inherit external app features (`Intents`); you need a file manager application in order to choose any file.

Compatible file managers:

* [OI File Manager](http://www.openintents.org/en/filemanager) ([open source](http://code.google.com/p/openintents/))

### <a name="anchor6"></a> Why aren't my settings saved?

Please use the `Back` key to leave all settings screens in order to trigger settings save.

### <a name="anchor7"></a> Why does "Mark all messages as read" say that there are messages I can't see?
    
K-9 lets you choose to only sync the most recent messages to your phone.
This particuar feature operates on all messages, even if you've chosen 
to sync only the last 10 messages to your phone.

### <a name="anchor8"></a> K-9 is taking ages to fetch messages, help!

Some device have very [inefficient storage](Storage). Try switching storage (3.400+ only).

### <a name="anchor9"></a> I'm having some trouble with a lot of concurrent connections to my IMAP server 

You've turned on "push" mail and marked a lot of folders for push. IMAP push requires one connection per folder.

### <a name="anchor10"></a> Why K-9 is using so much bandwidth to sync my POP mail?

K-9 normally doesn't take much bandwidth. It is comparable to other Android mail applications such as GMail. However, there may be some situations where K-9 can consume up to 150k of bandwidth everytime an account is refreshed.

This normally happen when you have a POP account that has a huge inbox folder. If you have a inbox of about 2500 messages in it, it would generate data exchange between K-9 and the POP server in the order of 120k per refresh query.

To prevent that to happen, you simply have to move all these messages in another folder in your account. We don't recommand to keep all your incoming messages into the inbox of your POP account.

### <a name="anchor11"></a> K-9 is crashing, please help!

If you can't find a similar problem at [[http://code.google.com/p/k9mail/issues/list]], please file a new issue and provide a [debug log](LoggingErrors) and detailed steps on how to reproduce the problem if possible.

### <a name="anchor12"></a> Where is the source code?

[[https://github.com/k9mail/k-9]]

See also: [How to build K-9 Mail](BuildingK9).

### <a name="anchor13"></a> Why are there no release notes/list of changes for version x?

We only publish [[release notes|https://github.com/k9mail/k-9/wiki/ReleaseNotes]] for stable releases that are also pushed to the Android Market. Stable releases have even minor version numbers (e.g. 3.600, 3.800). Stable releases are only updated to fix serious bugs (3.601, 3.602, etc.).

K-9 Mail packages with odd minor version numbers (e.g. 3.713, 3.900) are development builds. If you use them you should be prepared to encounter some newly introduced bugs. But, you also get to use the latest features; and by using the development versions you can help us to spot and fix those bugs early.

### <a name="anchor14"></a> What is the difference between pushing and polling?

Depending on what type of account you have configured, K-9 may support either push or poll for fetching new mail (see Account settings > Fetching mail). At this time, K-9 only supports push for IMAP accounts. Polling refers to the mail client periodically asking the mail server for new mail, on some configured time increment. Pushing refers to the mail client keeping an open connection to the mail server, so that the server can inform the client of new mail as soon as it is received. Pushing typically uses more battery for a few reasons. First, when you have any account configured to push, this keeps an Android service running at all times. This service keeps 1 open connection to the mail server for each folder configured to push (which also uses battery power). And lastly, pushing will typically lead to more frequent communications between the client and the server.

### <a name="anchor15"></a> Why is K-9 telling me, "Syncing disabled"?

It will say this if there is no network, or if there are no folders set up to pull or push (inbox by default will), or if pull and push are both disabled, or if syncing is disabled for all K-9 accounts.

Most of these settings are under Settings > Account settings > Fetching mail. See Folder poll frequency, Poll folders, and Push folders. To change a folder's class, long-press on the folder and select Folder settings.

The global K-9 setting is under Settings > Global settings > Network > Background sync.

### <a name="anchor16"></a> I added a new folder to the account on the server, but I don't see it in K-9

K-9 currently does not automatically update the list of folders. To refresh, while viewing the current folders, select Menu > Folders > Refresh Folders. This will also delete folders from K-9 that have been removed from the server.
