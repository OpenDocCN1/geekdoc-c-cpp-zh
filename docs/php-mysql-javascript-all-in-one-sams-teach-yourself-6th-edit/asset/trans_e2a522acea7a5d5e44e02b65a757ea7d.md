

## 在表单提交时发送邮件

你已经了解如何获取表单响应并将结果打印到屏幕上，因此你只差一步就能将这些响应发送到电子邮件中。然而，在学习发送邮件之前，请先阅读下一节，以确保你的系统已正确配置。

### mail() 函数的系统配置

在使用 mail() 函数发送邮件之前，你需要在 php.ini 文件中设置一些指令，以便该函数正常工作。使用文本编辑器打开 php.ini 并查找以下行：

```
[mail function]
; For Win32 only.
; http://php.net/smtp
SMTP = localhost
; http://php.net/smtp-port
smtp_port = 25

; For Win32 only.
; http://php.net/sendmail-from
;sendmail_from = me@example.com

; For Unix only.  You may supply arguments as well (default: "sendmail -t -i").
; http://php.net/sendmail-path
;sendmail_path =
```

如果你使用 Windows 作为 Web 服务器平台，则前两个指令适用于你。为了让 mail() 函数发送邮件，它必须能够访问有效的外发邮件服务器。如果你计划使用本机上的外发邮件服务器，php.ini 中的条目可能如下所示：

```
SMTP = smtp.yourisp.net
```

第二个配置指令是 sendmail_from，它是外发电子邮件 From 标头中使用的电子邮件地址。它可以在邮件脚本本身中被覆盖，但通常作为默认值运行，如本示例所示：

```
sendmail_from = youraddress@yourdomain.com
```

对于 Windows 用户，一个很好的经验法则是：无论你在该机器的电子邮件客户端中设置了哪个外发邮件服务器，都应该将其用作 php.ini 中 SMTP 的值。

如果你的 Web 服务器运行在 Linux/UNIX 平台上，则使用该特定机器的 sendmail 功能。在这种情况下，只有最后一个指令适用于你：sendmail_path。默认值是 sendmail -t -i，但如果 sendmail 位于奇怪的位置，或者你需要指定不同的参数，请随意这样做，如下所示示例（该示例不使用真实值）：

```
sendmail_path = /opt/sendmail -odd -arguments
```

在任何平台上对 php.ini 做出任何更改后，你必须重启 Web 服务器进程，更改才能生效。

## 创建表单

在清单 15.9 中，你将看到创建名为 feedback.html 的简单反馈表单的基本 HTML。此表单的 action 为 sendmail.php，你将在下一节中创建它。feedback.html 中的字段很简单：第 8 行和第 9 行创建名称字段和标签，第 10 行和第 11 行创建回复电子邮件地址字段和标签，第 12 行和第 13 行包含用户消息的文本区域和标签。

## 清单 15.9 创建简单反馈表单

```
1: <!DOCTYPE html>
2: <html lang="en">
3: <head>
4: <title>E-Mail Form</title>
5: </head>
6: <body>
7: <form action="sendmail.php" method="post">
8: <p><label for="name">Name:</label><br>
9: <input type="text" size="25" id="name" name="name"></p>
10: <p><label for="email">E-Mail Address:</label><br>
11: <input type="text" size="25" id="email" name="email"></p>
12: <p><label for="msg">Message:</label><br>
13: <textarea id="msg" name="msg" cols="30" rows="5"></textarea></p>
14: <button type="submit" name="submit" value="send">Send Message</button>
15: </form>
16: </body>
17: </html>
```

将清单 15.9 中显示的所有行放入名为 feedback.html 的文本文件，并将此文件放在 Web 服务器文档根目录中。现在使用 Web 浏览器访问该脚本，你应该会看到类似图 15.8 的内容。

![](img/fd1a045802321d7c8ab685a617971216_434_0.png)

### 图 15.8 清单 15.9 中创建的表单。

在下一节中，你将创建将此表单发送给收件人的脚本。

## 创建发送邮件的脚本

从概念上讲，此脚本与清单 15.4 中的脚本仅略有不同，后者只是将表单响应打印到屏幕上。在清单 15.10 中显示的脚本中，除了将响应打印到屏幕上之外，你还将它们发送到电子邮件地址。

### 清单 15.10 发送简单反馈表单

```
1: <?php
2: //start building the mail string
3: $msg = "Name: ". $_POST['name'] ."\n";
4: $msg .= "E-Mail: ". $_POST['email'] ."\n";
5: $msg .= "Message: ". $_POST['message'] ."\n";
6:
7: //set up the mail
8: $recipient = "you@yourdomain.com";
9: $subject = "Form Submission Results";
10: $mailheaders = "From: My Web Site <defaultaddress@yourdomain.com> \n";
11: $mailheaders .= "Reply-To: ".$_POST['email'];
12:
13: //send the mail
14: mail($recipient, $subject, $msg, $mailheaders);
15: ?>
16: <!DOCTYPE HTML>
17: <html>
18: <head>
19: <title>Sending mail from the form in Listing 15.9.</title>
20: </head>
21: <body>
22:     <p>Thanks, <strong><?php echo $_POST['name']; ?></strong>,
23:     for your message.</p>
24:     <p>Your e-mail address:
25:     <strong><?php echo $_POST['email']; ?></strong></p>
26:     <p>Your message: <br/><?php echo $_POST['message']; ?> </p>
27:     </body>
28: </html>
```

第 22–26 行打印到屏幕上的变量是 $_POST['name']、$_POST['email'] 和 $_POST['message']——即表单中的字段名称。它们的值作为 $_POST 超全局的一部分被保存。这对于将信息打印到屏幕上很好，但在此脚本中，你还想创建一个发送到电子邮件的字符串。对于此任务，你基本上通过串联字符串来构建电子邮件，形成一个长消息字符串，并使用换行符 (\n) 在适当位置添加换行。

第 3 至 5 行创建 $msg 变量，一个包含用户在表单字段中键入的值（以及一些标签文本）的字符串。此字符串构成电子邮件的正文。注意在第 4 行和第 5 行向 $msg 变量添加内容时使用串联运算符 (.=)。

第 8 行和第 9 行是电子邮件收件人和电子邮件主题的硬编码变量。显然，将 you@yourdomain.com 替换为你自己的电子邮件地址。如果你想更改主题，请随意更改！

第 10 行和第 11 行设置一些邮件标头，即 From: 和 Reply-to: 标头。你可以在 From: 标头中放入任何值；当你收到此邮件时，这是在电子邮件应用程序的 From 或 发件人 列中显示的信息。

### 注意事项

如果你的外发邮件服务器是 Windows 机器，则应将 \n 换行符替换为 \r\n。

mail() 函数使用五个参数：收件人、主题、消息、任何其他邮件标头和任何其他 sendmail 参数。在我们的示例中，我们仅使用前四个参数。这些参数的顺序在第 14 行中显示。

将这些行放入名为 sendmail.php 的文本文件，并将该文件放在 Web 服务器文档根目录中。使用 Web 浏览器返回表单，输入一些信息，然后单击提交按钮。你应该在浏览器中看到类似图 15.9 的内容。

![](img/fd1a045802321d7c8ab685a617971216_436_0.png)

### 图 15.9 sendmail.php 的示例结果。

如果你随后检查电子邮件，应该会有一条等待你的消息。它可能看起来类似图 15.10。

![](img/fd1a045802321d7c8ab685a617971216_436_1.png)

### 图 15.10 从 sendmail.php 发送的电子邮件。

### 注释

此示例不包括表单元素的任何服务器端验证，只是假设用户已在表单中输入了值。在实际情况下，你会在对邮件做任何事情之前检查表单中输入的值的存在性和有效性，也许可以从你在本章前面看到的 HTML5 表单验证开始。

## 总结

本章演示了如何创建 HTML 表单，这些表单使你的访问者在连接到后端处理脚本时能够向你提供信息。你了解了所有主要表单元素，包括有关表单的名称和 value 属性的一点内容。

