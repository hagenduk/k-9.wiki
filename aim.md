***
[|<toc](manual)  
[<yahoo](yahoo)  
[^common settings](presets)  
[>gmail](gmail)
***

**How do I use other email applications to send and receive mail from my AOL Mail account?**

**Here's how to read and send AOL Mail messages using other email applications:**
>In Outlook, Thunderbird, or whichever email application you’re using, find the Add Account Menu option or the Add new Account area in 'Account Settings'.
You might be prompted to select either IMAP or POP. AOL Mail supports both. What’s the difference?

**Difference between IMAP and POP**

**IMAP**
>These days, IMAP is the more common option. It keeps your email (and folders) on the remote email server, which means you have access from multiple locations – including mobile. 	

**POP**
>Requires you to download your Inbox (no folders) to your computer before you can read it—and, depending on settings, your email is deleted from the server as soon as it’s downloaded.

**Here’s how to access AOL Mail in another email application.**

**IMAP and POP Configuration Instructions:**

**IMAP Setup Information**

        IMAP Username: YourUsername@aol.com (or @love.com, @games.com, etc.)
        Incoming Mail Server: imap.aol.com (Use port 143 for standard or 993 for SSL connections)
        SMTP Outgoing Server Address: smtp.aol.com Set the port to 587
        SMTP Username: YourUsername@aol.com (or @love.com, @games.com, etc.)
        SMTP Password: password you use to login to Mail 

>For a secure connection, check the SSL option for IMAP/POP and TLS for SMTP in your mail program.

**POP Setup Information**

        POP Username:YourUsername@aol.com (or @love.com, @games.com, etc.)
        Incoming Mail Server: pop.aol.com (Use port 110 for standard or 995 for SSL connections)
        Remember to check the option to Leave messages on the server 
        SMTP Outgoing Server Address: smtp.aol.com Set the port to 587
        SMTP Username: YourUsername@aol.com (or @love.com, @games.com, etc.)
        SMTP Password: password you use to login to Mail 

>For a secure connection, check the SSL option for IMAP/POP and TLS for SMTP in your mail program.

**Here’s what you won’t get or see when accessing AOL Mail from another application:**

    AIM: Your buddies!
    Message Status: You will not be able to check the status of a sent message or retrieve unopened email from AOL users.
    Spam: The Report Spam button is not available on IMAP. To report messages as spam, move them to your email application’s Spam folder.
    Deleted mail: Some applications show deleted email in the original folder with the message flagged for deletion (such as Outlook or Eudora), while other applications do not show these emails. 

**Are Your Emails Getting Deleted?**
>If you're missing emails when you sign into mail.aol.com, make sure you select "Leave messages on server" in the other email's POP settings. Here's how (and why :-).

**Why are emails missing, or showing up in my Old, Recently Deleted or Trash folders?**

**When messages are missing = POP issue**
>Are you missing messages when you sign into your account at mail.aol.com? Check the POP settings in whatever other program you use to check your AOL Mail (Outlook, Mac Mail, Entourage, etc.; and mail on your mobile).
In that program's POP settings, make sure "Leave messages on server" is selected. That keeps the messages in your AOL inbox as well as importing them to wherever else you view them.
For Outlook, here's what that looks like. You can find this option on the Advanced tab of 'Internet E-mail Settings' after clicking More Settings... in the Add New E-mail Account tool:

![mail pop](http://help.aol.com/Platform/Publishing/images/mail%20pop.gif)

>In whatever program you're using, check the box to "Leave a copy of messages on the server."

**When messages are 'Read' or show up in 'Old', 'Recently Deleted' or 'Trash' = IMAP issue**
>Do messages mysteriously appear as 'Read', or go straight into Old, Recently Deleted or Trash? You probably check your AOL mail using another program (Outlook, Mac Mail, Gmail, etc.) ... or perhaps from another device (the mail client on your mobile phone, for example). True? If so, then this is an IMAP issue.
IMAP syncs a mail account across different devices and programs. So when you read one of your AOL Mail messages on your mobile, or in Outlook, the message then shows up as 'read' everywhere else. That's why it would appear in your Old folder when you sign into mail.aol.com. And with IMAP, if you delete a message while checking mail on your mobile device or somewhere else, it's also deleted when you sign in at mail.aol.com. It will be in Trash.

**POP vs. IMAP**

**POP pulls**
>POP pulls your mail -- downloads it -- into the application where you read it (Outlook, Mac Mail, etc.) That means any new messages get saved wherever you download them (in Outlook, Mac Mail, etc.). Then, unless you've selected "leave a copy of messages on the server", POP deletes the messages from their original location. In this case, that's the AOL Mail servers.

**IMAP syncs**
>IMAP doesn't do this. IMAP synchronizes the read/unread status of your mail and leaves it in both places -- in the email application where you are reading your mail (Outlook, Mac Mail, etc.) as well as at mail.aol.com. If a message is read in either place, it appears as "Read" in both places. If it's unread, it appears as "Unread" in both places. If a message is moved to Trash, it's moved to Trash both places. Etc.
Make sense? Quiz is this Friday (multiple choice).
;-)

***
[|<toc](manual)  
[<yahoo](yahoo)  
[^common settings](presets)  
[>gmail](gmail)
***