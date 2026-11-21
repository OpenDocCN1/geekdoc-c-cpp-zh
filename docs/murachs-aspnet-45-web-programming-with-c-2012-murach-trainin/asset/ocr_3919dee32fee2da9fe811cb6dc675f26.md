# # How to send email

When you create a web application, you often need to send email messages from the application. For instance, when a user makes a purchase from an e-commerce site, a web application usually sends the customer an email that confirms the order. Or, if a serious error occurs, the web application often sends the support staff an email message that documents the error. In the topics that follow, you'll learn how to send email from your ASP.NET applications.

# ## An introduction to email

You're probably familiar with mail client software such as Microsoft Outlook or Outlook Express that allows you to send and retrieve email messages. This type of software communicates with a mail server that actually sends and retrieves your email messages. Most likely, your mail server software is provided by your Internet Service Provider (ISP) or through your company.

The diagram in figure 20-1 shows how this works. The two protocols that are commonly used to send email messages are SMTP and POP. When you send an email message, the message is first sent from the mail client software on your computer to your mail server using the SMTP protocol. Then, your mail server uses SMTP to send the mail to the recipient's mail server. Finally, the recipient's mail client uses the POP protocol to retrieve the mail from the recipient's mail server.

A third protocol you should know about is MIME, which stands for Multipurpose Internet Mail Extension. Unlike SMTP or POP, MIME isn't used to transfer email messages. Instead, it defines how the content of an email message and its attachments are formatted. In this chapter, you'll learn how to send messages that consist of simple text as well as messages that use HTML.