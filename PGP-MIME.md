# PGP/MIME

This project adds PGP/MIME support to K-9 Mail as requested [here](https://github.com/k9mail/k9mail`pgp`mime/wiki). The changes described in the following sections were made to K-9 Mail to encrypt and decrypt PGP/MIME messages using the APG and OpenPGP API.

## Encryption

### Example Message

`Return-Path: <example@mail.com>`  
`Received: from client`  
        `by mail.com`  
        `for <example@mail.com>  `
        `(version=TLSv1.2 cipher=ECDHE-RSA-RC4-SHA bits=128/128);`  
        `Sun, 30 Nov 2014 13:55:17 -0800 (PST)`  
`User-Agent: K-9 Mail for Android`  
`MIME-Version: 1.0`  
`Content-Type: multipart/encrypted; protocol="application/pgp-encrypted"; boundary="------W69KLSP1IBGC692SOKVO1IGP451TM4"`  
`Content-Transfer-Encoding: 7bit`  
`Subject: PGP test`  
`From: Example <example@mail.com>`  
`Date: Sun, 30 Nov 2014 22:55:13 +0100`  
`To: "example@mail.com" <example@mail.com>`  
`Message-ID: <HVLA8MC@mail.com>`  

`------W69KLSP1IBGC692SOKVO1IGP451TM4`  
`Content-Transfer-Encoding: 7bit`  
`Content-Type: application/pgp-encrypted`  
`Content-Disposition: attachment;`  
 `size=10`  

`Version: 1`  
`------W69KLSP1IBGC692SOKVO1IGP451TM4`  
`Content-Transfer-Encoding: 7bit`  
`Content-Type: application/octet-stream;`  
 `name="encrypted.asc"`  
`Content-Disposition: inline;`  
 `filename="encrypted.asc";`  
 `size=886`  

`-----BEGIN PGP MESSAGE-----`  
`Version: APG v1.1.1`  

`hQIMA/8O0pj1GnmmAQ/+Iipc9d8ayNyLskAILoU8EEFB7v771hc51DGteofUYUn/`  
`ExMS6ztDv+Lf9XLdQYwOrmEFgXP9c4wilvD+SjPwWUbag5RwYf0jI/oY4mGA/tJW`  
`2Yc7e+POaHPCvdg9IloiYSJTYTW1Cfkz0Dzm80T9ob7rigKvGCSSLpdZlY3iqYpn`  
`7ZxWcOn/bcVS97Y/8PDF46vM2VycddGmgZX55xTstPtPrNUoSmXZzcIe7eSpNvS9`  
`82iKib1m7j1zU29DabomZFfHPHpggradN0A94ts5P908RQ3k52jBC+ihUxtKD0N5`  
`26V7RRnzGiFbsAudSbxyhTNvzVsMPt89R998c7KtXoNkhUocqmAfPAQHxypadMRq`  
`5sWO2alDSPqLyZb/bSDCIMxyoY9FaiEFIvRPRHDYLCsQeNMsgNtWxoX/D2KvTUT/`  
`TKcK7J/UNxGSZYoK5LiyTenfqMdwSgaWdJJCg9AIMCu6IdWYH6BMdKcucgx1tEam`  
`ky81DQ8uF8vQTC/+R2UKU7QbCO0sUoAMURPv36dwDFtZ3h8eu4XTz7p0O9krI6/j`  
`2kRK/IktkKN7rrGkL+0FeqWsWyzNWyoc7emcCu0w96a2pE+/gXHY8vTC3q5zp1hE`  
`mlTr4f3fntRm2qfNFfYPPDkCpsMvkGSW9HDrhGu22meZyDmVrm3N9bMdGMBCbtHS`  
`PwFf9k1HiAYGttpKPIKxpUBuVLPeLvuAYIQNHdavN1fNCSuuczBnmds/Q7H1FjNW`  
`hbz8wvf4W3tq7Y5IGEsKjg==`  
`=3EMO`  
`-----END PGP MESSAGE-----`  

`------W69KLSP1IBGC692SOKVO1IGP451TM4--`

### Creating a PGP/MIME message

In Order to send PGP/MIME messages the PGP/MIME option must be enabled in K-9 crypto settings. This option was added by modifying the `Account` and `AccountSettings` classes as well as the corresponding XML files `account_settings_preferences.xml` and `settings.xml`.

A PGP/MIME message is a multipart message consisting of two body parts.
The first body part (content type: "application/pgp-encrypted") contains version information. The contents of this body part are not supposed to be encrypted.
The second body part (content type: "application/octet-stream") contains an encrypted MIME message.
The following is an overview of the steps required to create a PGP/MIME message:

#### 1. Create a simple MIME message

Create a simple MIME message that contains the confidential data (usually a text body with optional attachments), but no additional header information like sender, recipients, sent date or subject.
This MIME message is created by calling the method `createPGPMessageString()` in the `MessageCompose` class. This methods calls `createMessage(boolean isDraft, boolean isPGPMime)` and will discard all unnecessary header information as the `isPGPMime` flag is set.
Here is an example of a MIME message created by this method:

`MIME-Version: 1.0`  
`Content-Type: text/plain;`  
` charset=utf-8`  
`Content-Transfer-Encoding: 8bit`  

`Simple plaintext MIME message example`

#### 2. Encrypt simple MIME message

The next step is to encrypt the result string of the `createPGPMessageString()` call. This is done by calling the encryption method of the APG provider (`Cryptoprovier.encrypt(Activity activity, String data, PgpData pgpData)`) or the OpenPGP provider (`executeOpenPgpMethod(Intent intent)`). Afterwards the `mPGPData` variable will be set with the encrypted content.

#### 3. Create a PGP/MIME messsage with encrypted content

It's required to create a PGP/MIME message containing the encrypted data (see Example Message). This is done by calling the `createMessage(boolean isDraft, boolean isPGPMime)` method again without the `isPGPMime` flag set. This time all required header information like sender and recipients are set. The Method `createPGPMimeMultipart()` is called which creates a MimeMultipart containing the two body parts for version information and encrypted data from the `mPGPData` variable. For this MimeMultipart the correct content type must be set (Content-Type: multipart/encrypted; protocol="application/pgp-encrypted"). To set the protocol, an additional variable was added to the MimeMultipart class. This content type also requires 7-bit encoding that is selected by calling `getEncodingforType(String type)` in `MimeUtility`. The MimeMultipart is the body part of the PGP/MIME message that can be sent by calling the `performSend()` method.


## Decryption

PGP/MIME messages were not supported. This means that when a PGP/MIME message was opened the error message "pgp mime is not supported yet" was displayed and the content of the encrypted mail was stored in an attachment.

### Step 1: Retrieve the encrypted content
At first the method `getTextForDisplay` from the class `LocalMessage` in `LocalStore` is called in the method `setMessage` in the class `SingleMessageView`. This method extracts the body of the message. In case that the message is encrypted with PGP/MIME all methods fail because the messagebody is empty. All data is stored in the attachment namend `encrypted.asc`. If no information was gathered and the message has two attachments the function `retrieveAttachmentContent` in `LocalMessage` is called. This method accesses the SQL-Lite Database (Table `messages`) to determine the unique ID of the message and then accesses the Database again (Table `attachments`) to retrieve the uri (field `content_uri`) to the second attachment wich is namend encrypted.asc. (TODO: maybe implement a check that assures that this attachment is really namend encrypted.asc?). Then the content resolver is used to open the file and read in the inputstream that is then passed back as the result of the `getTextForDisplay` method. Now the encrypted message is displayed.

### Step 2: Enable decryption
To trigger the decryption of a message the decrypt button has to be pressed. This button is part of the class `MessageCryptoView`. This is class is also source of the error message "PGP/MIME is not supported yet". Also `isPGPMIME` will be set to true. This is important for the different handling of PGP/MIME and PGP/Inline messages later. On the very end instead of the error message the decrypt button is enabled. To decrypt the text the text has to be known. Therefore the local variable `mPGPMIMEText` is filled by the method `setMessage` in the class `SingleMessageView`. If the `onClickListner` for the `mDecryptButton` was not able to find a `part` to decrypt, the `mPGPMIMEText` will be parsed to the `decrypt` method in the `CryptoProvider`. The `CryptoProvider` will pass the encrypted message to the `APG` class wich will pass the message via an intent to the APG app. 

### Step 3: Decrypt
The APG app decrypts the message with the key and password the user provides. Then the `OnDecryptActivityResult` method is triggered in the `APG` class. This writes the decrypted message to the `PgpData` object and causes the `SingleMessageView`/`MessageCryptoView` to run the `updateLayout` method. The decrypted content is a new PGP/MIME message as string.

### Step 4: Show the decrypted content
The next step is to display the decrypted content. After the decryption the process is returned back to the method `setMessage` in the class `SingleMessageView`. There are two different scenarios. If the message was encrypted as PGP/INLINE message, the decrypted text ll be directly displayed and the message attachments ll be rendered in the method `renderAttachments`. Otherway it should be a PGP/MIME message. In this case a new MIME message will be created from the decrypted text using `IOUtils` methods. The first body part of this message represents a message text. The further body parts are attachments. The text will be displayed through its passing to the method `loadBodyFromText`.

### Step 5: Show the attachments
In the K-9 project the attachments are represented through 'LocalAttachmentBodyPart'. So body parts of the new created MIME message, that attachments are, must be converted in this type. This occurs in the method `setMessage` in the class `SingleMessageView` and additionally to each converted part are added necessary MIME headers (HEADER_CONTENT_TYPE, HEADER_CONTENT_TRANSFER_ENCODING, HEADER_CONTENT_DISPOSITION, HEADER_CONTENT_ID). After the converting process the MIME message is passed to `AttachmentView`, that is responsible for displaying of list of attachments. 

_However there is a big difference by working with attachments. The original K-9 project does not support encryption/decryption of attachments. So by the receiving of PGP/INLINE encrypted messages attachments are not encrypted and will be saved locally. But in our case by the receiving of PGP/MIME encrypted messages attachments with text are encrypted and after the decryption, pursuing security policies, the encrypted text and attachments must not be persistent._ 

### Step 6: Open the attachments
By clickling on any attachment to open it the process will be delegated to the method `onViewButtonClicked` in `AttachmentView`. If the attachments belongs to a PGP/MIME message, so it will be saved to a temporary file and send to 'ShowAttachmentActivity', that was implemented to display a content of temporary files. Right now only text files and images are supported. 