# Setting up an email account

When starting K-9 Mail for the first time you are greeted with a welcome screen. Click "Next" to start the account creation wizard.

[[/screenshots/smaller/welcome_screen.png|align=left]]

If you already set up K-9 Mail and want to create another account, press the menu button and select "Add account"

[[/screenshots/smaller/account_list_add_account.png|align=left]]

First you are asked for your email address and password.

[[/screenshots/smaller/account_setup_step1_empty.png|align=left]]

The buttons "Manual setup" and "Next" become only activated after a correctly formatted email address and a password have been typed in.

[[/screenshots/smaller/account_setup_step1_filled_in.png|align=left]]

If you choose "Next" and the domain part of your email address is known to K-9 Mail, the connection settings for the incoming and outgoing server are automatically set up for you. This is the case for some large email providers, e.g. Gmail, Hotmail, and Yahoo!

## Configuring the incoming server

If the domain is unknown to K-9 Mail or the "Manual setup" button is used, you have to manually enter your server settings. But first you are asked for the account type. Available options are POP3, IMAP, and WebDAV (supported by Exchange versions up to 2007).

[[/screenshots/smaller/account_setup_step2_account_type_selection.png|align=left]]

All of these are names of protocols to access your mailbox. If your email provider supports it, we strongly recommend you use IMAP. It is superior to the others and well supported by K-9 Mail.


The following chapters describe the steps necessary to set up an account using the given protocol.

### IMAP

The following two images show all the IMAP related settings. Later we describe them in detail.

[[/screenshots/smaller/account_setup_step3_imap_incoming_server_1.png|float|align=left]]
[[/screenshots/smaller/account_setup_step3_imap_incoming_server_2.png|align=left]]

**Username**: This is the username that's needed to authenticate to the IMAP server. The field is initialized with the user part of your email address. But often the username you have to use is equal to your email address.

**Password**: Here you enter the password to access your emails. The password you entered at the first step of the account creation process is pre-entered here. So you shouldn't need to change it.

**IMAP server**: This is the hostname or IP address of your IMAP server.

**Security type**: This specifies the cryptographic protocol that should be used when connecting to your IMAP server. Available options are:

* None: This doesn't use any transport security at all.
* SSL (if available): SSL/TLS is used but the certificate isn't checked.
* **SSL (always)**: SSL/TLS is used and it's checked if the certificate is valid.
* TLS (if available): The STARTTLS method is used if available; the certificate isn't checked. If STARTTLS is not available, no encryption is used at all.
* **TLS (always)**: The STARTTLS method is used and the certificate is checked for validity.

*Note*: Avoid using the options *"None"*, *"SSL (if available)"*, and *"TLS (if available)"* if you can. Check the chapter [[Security|Manual-Security]] for more information on this.

**Authentication type**: This specifies which authentication method to use. Available options are:

* **PLAIN**: This is the default method. You shouldn't need to change this.
* **CRAM_MD5**: Use this if your server doesn't support transport security but supports the CRAM_MD5 authentication method.

**Port**: This is the port number the IMAP server is listening on. Most of the time you don't want to change this.

**IMAP path prefix**: The content of this field is prepended to IMAP folder names before use. The main usage is to manually select which IMAP namespace to use. Usually, you don't need to change this.

**Use compression on network**: If your server supports compression (DEFLATE) it is used on the selected networks to minimize the amount of data transferred. Selecting this, even if your server doesn't support compression, doesn't cause problems. So there should be no need to change this.

After clicking "Next" K-9 Mail tries to connect to the server to verify the settings. This means you need to have a working network connection to continue the setup.

[[/screenshots/smaller/account_setup_step3.5_imap_checking_incoming_server_settings.png|align=left]]

Continue with the chapter *Configuring the outgoing server*.

### POP3

...

### WebDAV (Exchange)

...

## Configuring the outgoing server

To be able to send mail K-9 Mail needs to know the settings to your provider's SMTP server. In this step of the account creation process you have to provide those details. Below is an explanation of the different settings.

[[/screenshots/smaller/account_setup_step4_smtp_outgoing_server_1.png|float|align-left]]
[[/screenshots/smaller/account_setup_step4_smtp_outgoing_server_2.png|align=left]]

**SMTP server**: This is the hostname or IP address of your SMTP server.

**Security type**: This specifies the cryptographic protocol that should be used when connecting to your SMTP server. Available options are:

* None: This doesn't use any transport security at all.
* SSL (if available): SSL/TLS is used but the certificate isn't checked.
* **SSL (always)**: SSL/TLS is used and it's checked if the certificate is valid.
* TLS (if available): The STARTTLS method is used if available; the certificate isn't checked. If STARTTLS is not available, no encryption is used at all.
* **TLS (always)**: The STARTTLS method is used and the certificate is checked for validity.

**Port**: The port number your provider's SMTP is listening on. If the default setting doesn't work for you, try using *587*.

**Require sign-in**: Tells K-9 Mail whether or not to authenticate to the server. In almost all cases this needs to remain checked.

**Authentication type**: This specifies which authentication method to use. Available options are:

* **PLAIN**: This is the default method. You shouldn't need to change this.
* **CRAM_MD5**: Use this if your server doesn't support transport security but supports the CRAM_MD5 authentication method.

**Username**: The username that's needed to authenticate to the SMTP server. This is usually equal to the username of the incoming server.

**Password**: The password that's needed to authenticate to the SMTP server. This is usually equal to the username of the incoming server.

To complete the outgoing server configuration click "Next". And again, K-9 Mail tries to connect to the server to verify the settings you just entered.

[[/screenshots/smaller/account_setup_step4.5_smtp_checking_outgoing_server_settings.png|align=left]]

## Account options

After successfully setting up the incoming and outgoing servers, you can now configure some basic settings on how often K-9 Mail checks for new messages, if you want to be notified of new mail, etc.

[[/screenshots/smaller/account_setup_step5_account_options.png|align=left]]

**Folder poll frequency**: Here you specify in what interval K-9 Mail should check the incoming server to see if there are new messages. Available options are:

* Never
* Every minute
* Every 5 minutes
* Every 10 minutes
* Every 15 minutes
* Every 30 minutes
* Every hour
* Every 2 hours
* Every 3 hours
* Every 6 hours
* Every 12 hours
* Every 24 hours

**Enable push mail for this account**: This option is only available for IMAP accounts. When it is enabled a long-living connection to the IMAP server is established so K-9 Mail can be notified by the server when a new message arrived.

**Number of messages to display**: This value determines how many messages are downloaded and displayed. Available options are:

* 25 messages
* 50 messages
* 100 messages
* 250 messages
* 500 messages
* 1000 messages
* all messages

Higher values have some performance implications. Read the description of the setting *Local folder size* in chapter [[Account settings|Manual-AccountSettings]] for more information.

**Notify me when mail arrives**: If this is checked you are notified when a new message was downloaded. Notification type (LED, vibration) and ringtone can be configured later. See *Notifications* in chapter [[Account settings|Manual-AccountSettings]].

**Notify me while mail is being checked**: If this option is enabled K-9 Mail will inform the user when an account is being synchronized by displaying a message in the Android title bar.

## Last step

To complete the account creation you have to fill out the following two fields:

[[/screenshots/smaller/account_setup_step6_account_name.png|align=left]]

**Give this account a name** (optional): This is the name of the account that will be displayed in the account list. If you leave this field empty the email address associated with this account will be used.

**Type your name**: This will be used as your name for messages sent using this account.