FIGURE 4.1 Internet Explorer cannot display the web page

![](bbox=[0.3, 0.12, 0.77, 0.35])

> > I find it useful to amend the Hosts file of the host machine (if this is running a Windows version) so that the Host knows the TCP/IP address to use if http://SPF1 is used from the host machine. (Hosts is in C:\\Windows\\system32\\drivers\\etc and the file already includes an example of what to write.) For most of the book, however, I used the TCP/IP address when accessing the server from the host machine, so amending the Hosts file isn't necessary. Try working without it for at least the next few hours to get full benefit from them.

We need an alternative to using http://SPF1, which is to use the TCP/IP address of the site rather than the server name. To use the TCP/IP address, follow these steps:

+   1. Open the command prompt and enter ipconfig /all. Figure 4.2 shows the output of this command.

FIGURE 4.2 The result of ipconfig /all

![](bbox=[0.29, 0.62, 0.77, 0.85])

> > If your VM and the host system are both part of an AD domain, the rules for that domain might automatically give your server a domain name such as spf1.domainname.com, and in such a case, access from the host system might work.