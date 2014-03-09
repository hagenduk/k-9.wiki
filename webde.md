***
[|<toc](manual)  
[<gmail](gmail)  
[^common settings](presets)  
[>Managing your mail](Manual-ManagingMail)
***

**IMAP**
>steht Ihnen nur im WEB.DE Club zur Verfügung
Per IMAP können Sie mit einem Programm Ihrer Wahl in Echtzeit auf Ihr Postfach zugreifen. Sämtliche Aktionen (E-Mail löschen, verschieben etc.) werden direkt auf dem Server ausgeführt.
In vielen E-Mail-Programmen können Sie die IMAP-Ordner mit den Ordnern in Ihrem WEB.DE Postfach nicht richtig verknüpfen, weil die jeweiligen Programme eigene Ordnernamen verwenden und diese sich nicht ändern lassen (zum Beispiel "Trash" statt "Papierkorb"). Mit den E-Mail-Programmen Apple Mail, Windows Live Mail oder Thunderbird können Sie alle Ordner verknüpfen.

**Posteingang:**

        Server: imap.web.de
        Port: 993
        Verschlüsselung: SSL-Verschlüsselung
>(Steht in einem Programm "SSL" nicht zur Verfügung, genügt es, die Option "Verschlüsselung" zu aktivieren.)

**Postausgang:**

        Server: smtp.web.de
        Port: 587
        Verschlüsselung: STARTTLS
>(Steht in einem Programm "STARTTLS" nicht zur Verfügung, nutzen Sie bitte das Protokoll "TLS". Existiert auch hierfür keine Option, genügt es, die Option "Verschlüsselung" zu aktivieren.)

**POP3**
>steht für die englische Abkürzung "Post Office Protocol Version 3". Per POP3 werden E-Mails von einem Server in ein E-Mail-Programm übertragen und gleichzeitig vom jeweiligen Server gelöscht.

**Posteingang:**

        Server: pop3.web.de
        Port: 995
        Verschlüsselung: SSL-Verschlüsselung
>(Steht in einem Programm "SSL" nicht zur Verfügung, genügt es, die Option "Verschlüsselung" zu aktivieren.)

**Postausgang:**

        Server: smtp.web.de
        Port: 587
        Verschlüsselung: STARTTLS
>(Steht in einem Programm "STARTTLS" nicht zur Verfügung, nutzen Sie bitte das Protokoll "TLS". Existiert auch hierfür keine Option, genügt es, die Option "Verschlüsselung" zu aktivieren.)

**Welche Ordner werden per POP3 abgerufen?**
>Standardmäßig wird nur der Ordner Freunde & Bekannte per POP3 abgerufen. In der Ordnerverwaltung können Sie festlegen, welche Ordner zusätzlich in den Posteingang Ihres E-Mail-Programms übertragen werden. Darüber hinaus haben Sie die Möglichkeit, eine Benachrichtigungs-Mail für jeden Ordner einzurichten. Diese E-Mail informiert Sie über neue Mails in dem jeweiligen Ordner.

**Wie oft kann ich meine E-Mails per POP3 abrufen?**
>Der Abruf per POP3 ist bei WEB.DE FreeMail alle 15 Minuten und im WEB.DE Club jede Minute möglich.

***
[|<toc](manual)  
[<gmail](gmail)  
[^common settings](presets)  
[>Managing your mail](Manual-ManagingMail)
***