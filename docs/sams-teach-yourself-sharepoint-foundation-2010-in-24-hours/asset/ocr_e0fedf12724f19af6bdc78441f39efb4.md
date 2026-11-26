![](bbox=[0.26, 0.115, 0.65, 0.24])

FIGURE 21.1 Making sure users have good email addresses

After checking that all the users have valid email addresses, start at the bottom of the principal-components list (this list is a couple of paragraphs above this section), and work upward. In this test case, make sure that the users you use for workflow—I use MyAdmin and the administrator—have valid email addresses. Also, for reasons revealed later, use one or more addresses at your local ISP unless you run Exchange in a work environment.

# Ensuring You Have a Working SMTP Server

Remember from Hour 11, “Using What We’ve Learned So Far in a Site,” you learned that to get alerts to work, you must specify your outgoing email specifications and that the difficulty is writing the correct server name. That assumed you actually had an SMTP server. In a work setting, that is likely to be the case. If you try to follow this book at home, however, that probably won’t be the case (until you install one).

A free SMTP server that works and has some good options is PostCast Server. Be aware that it doesn’t seem to work in the free version for Gmail and Hotmail addresses; so make sure you always use your local ISP email address for your test users.

> The (nonfree) professional version should send messages to Gmail addresses. The Professional version costs $49. A free 30-day trial is available, so you can check it out at http://www.postcastserver.com/download/.

By the Way

The website for the free version of PostCast Server is www.postcastserver.com/download/release.aspx?p=3. As when I wrote my book on WSS 3.0, the version available there is version 2.6.0. When installing it I followed the defaults.

> It's a matter of choice whether you set the processing of messages to Immediately or Manually (the default). I suggest you set to Manually, and after you know everything works, switch to Immediately. While performing your first tests, however, it's easier to follow the process if you can see when a message arrives in your SMTP system.

By the Way