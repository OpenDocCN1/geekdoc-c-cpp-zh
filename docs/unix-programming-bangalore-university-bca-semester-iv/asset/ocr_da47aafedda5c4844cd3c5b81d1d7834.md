```
[amrood]$ cat /etc/syslog.conf | sed -n '/^[[:alpha:]]/p'
authpriv.* /var/log/secure
mail.* -/var/log/maillog
cron.* /var/log/cron
uucp.news.crit /var/log/spooler
local7.* /var/log/boot.log
```

The following table is a complete list of the available character class keywords in GNU sed.

| Character Class | Description |
|---|---|
| [[alnum:]] | Alphanumeric [a-z A-Z 0-9] |
| [[alpha:]] | Alphabetic [a-z A-Z] |
| [[blank:]] | Blank characters (spaces or tabs) |
| [[ctrl:]] | Control characters |
| [[digit:]] | Numbers [0-9] |
| [[graph:]] | Any visible characters (excludes whitespace) |
| [[lower:]] | Lowercase letters [a-z] |
| [[print:]] | Printable characters (noncontrol characters) |
| [[punct:]] | Punctuation characters |
| [[space:]] | Whitespace |
| [[upper:]] | Uppercase letters [A-Z] |
| [[xdigit:]] | Hex digits [0-9 a-f A-F] |

# Aampersand Referencing

The sed metacharacter and represents the contents of the pattern that was matched. For instance, say you have a file called phone.txt full of phone numbers, such as the following:

+   - 5555551212
+   - 5555551213
+   - 5555551214
+   - 6665551215