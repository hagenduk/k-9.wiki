Dear gentleman.

I’m an android developer in Korea. My name is Richard.
I’ve developed an document viewer.
Our user send an email with attachment.
This attached file has “*.csd” extention. This file format is similar to pdf.

I want to execute my document viewer when this attached file(“*.csd”) “view button” is clicked.(not save in button)
So I inserted below intent-filter in AndroidManifest.
<intent-filter> 
<action android:name="android.intent.action.VIEW" />
       <category android:name="android.intent.category.DEFAULT" />
       <data android:scheme="file" /> 
       <data android:mimeType="*/*" />
       <data android:pathPattern=".*\\.csd" />
       <data android:host="" />
</intent-filter>

But, When attached file(“*.csd”) “view button” is clicked, K-9 show a toast message.
“Can not find viewer for application/octet-stream”

So, I added an intent-filter.
<intent-filter>
       <action android:name="android.intent.action.VIEW" />
<category android:name="android.intent.category.DEFAULT" />
       <data android:mimeType="application/octet-stream" />
       <data android:pathPattern=".*\\.csd" />
       <data android:host="*" />
</intent-filter>

In this case,
when “view button” is clicked, my document viewer executed.
But, filePath is “/305ec075-d689-4a6e-b9d7-7b93fffec4fb/21/VIEW” from intent.getData().getPath() in my document viewer.

How can I execute my document viewer,
and how can I get the file path of attached file through the intent when "view button" is clicked.

Could you know me how to do this?
I really wait your reply. (My email address is f54508@d2r.co.kr)
Thanks.

Best regards.