messages, you should use a little more caution. In between each fuzzed test case, you send known good SMS messages. You can try to verify that the device successfully received these messages before continuing with further fuzzing. You do this by querying the sqlite3 database used to store SMS messages by CommCenterClassic:

```
# sqlite3 /private/var/mobile/Library/SMS/sms.db
SQLite version 3.7.7
Enter ".help" for instructions
sqlite> .tables
_SqliteDatabaseProperties message
group_member msg_group
madrid_attachment msq_pieces
madrid_chat
```

The madrid tables have to do with multimedia messages and contain filenames of images sent via MMS. For SMS, the most important table is called “message.” Within this table are a few interesting columns. One is an increasing integer called ROWID. Another is text, which holds the text of the message.

The following command, issued on a jailbroken iphone, displays the contents of the last SMS message received by the device:

```
# sqlite3 -line /private/var/mobile/Library/SMS/sms.db 'select
text from message where ROWID = (select MAX(ROWID) from message);'
```

Given a random number, the following Python code checks to make sure that the iPhone can still process and store standard SMS messages. It assumes that the user has established public key authentication to the ssh server running on the iOS.

```
def eight_bit_encoder(string):
    ret = ''
    strlen = len(string)
    for i in range(0,strlen):
        temp = *0x2* % ord(string[i])
        ret += temp.upper()
    return ret
```

```
def create_test_pdu(n):
    tn = str(n)
    ret = '079194710600430440D09194719646656F8006090108211421540'
    ret = '*02x' % len(tn)
    ret += eight_bit_encoder(tn)
    return ret
```

```
def get_service_check(randomnum, ip):
    pdu = create_test_pdu(randomnum)
    send_pdu(pdu)
```