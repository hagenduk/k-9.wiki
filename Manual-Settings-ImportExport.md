# Settings Import & Export
K-9 Mail has a lot of options that allow a user to tune the appearance and behavior of the app. It can take a considerable amount of time to configure it according to one's wishes. So, to make re-installations (e.g. when switching devices) easier, K-9 Mail support importing and exporting all settings ([Global settings](Manual-GlobalSettings), [Account settings](Manual-AccountSettings), and [Folder settings](Manual-FolderSettings)).


## Export
To export your current settings and accounts...

1. Go to the [home screen](Manual-homescreen).
1. Select "Settings Import & Export" from the menu. A new menu pops up.
1. Select "Export settings and accounts" from that menu.

K-9 Mail stores files with your exported settings on your external storage in the directory `com.fsck.k9`, e.g. `/storage/sdcard/com.fsck.k9/settings.k9s`.
You can now move this file to a new device or just keep it there when you uninstall and then re-install K-9 Mail on the same device.

**Note**: For security reasons K-9 Mail does not export your passwords. This means you have to re-enter them during import.

[![Settings Import & Export menu (part 1)](screenshots/smaller/account_list_settings_import_export_1.png)](screenshots/account_list_settings_import_export_1.png)
&nbsp;
[![Settings Import & Export menu (part 2)](screenshots/smaller/account_list_settings_import_export_2.png)](screenshots/account_list_settings_import_export_2.png)
&nbsp;
[![Settings Import & Export menu (part 3)](screenshots/smaller/account_list_settings_import_export_3.png)](screenshots/account_list_settings_import_export_3.png)


## Import
When starting a newly installed copy of K-9 Mail you can import previously exported settings by selecting "Import settings" on the welcome screen.

[![Welcome screen](screenshots/smaller/welcome_screen.png)](screenshots/welcome_screen.png)

You can also start the import process when you have already set up K-9 Mail. In that case follow the instructions listed under [Export](#export), but in the last step select "Import settings" rather than "Export settings and accounts".


You will then be asked to select the file to import. For that to work you need to have a supported file manager installed. We highly recommend [OI File Manager](https://play.google.com/store/apps/details?id=org.openintents.filemanager) (also [available on F-Droid](https://f-droid.org/repository/browse/?fdid=org.openintents.filemanager)).

After selecting a valid settings file you can choose whether or not you want to import the stored global settings, and which of the accounts stored in that file should be imported.

[![Import selection](screenshots/smaller/import_selection.png)](screenshots/import_selection.png)

When the import is complete you will be asked to provide the passwords to all the accounts you just imported.

[![Activate account](screenshots/smaller/import_activate_account.png)](screenshots/import_activate_account.png)

You can defer the account activation by pressing "Cancel", but you won't be able to use the account until you provide a password.

