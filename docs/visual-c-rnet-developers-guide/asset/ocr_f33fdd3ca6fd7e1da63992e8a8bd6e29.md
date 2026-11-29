there are limits to what you can do with its interface, but the latest browsers are a big improvement over those originally used to cruise the Internet.)

We've already looked at all of the pieces you need to create an HTML-accessible tool. You can use these techniques for more than just application to server communication, they also come in handy for many component-level applications as well. For example, instead of creating a standard EXE as in the past, we could create a client-side ATL component. This component can appear within an application, a Web page, or any other location where the user could easily access components.

The point is that all you really need to build an administrator tool that relies on HTML instead of standard applications is a component and some type of Web page. Using an ASP script provides you with the ultimate flexibility that scripts can provide and the security of using a component. In sum, the ability to create useful HTML tools for the administrator isn't any more complex than what you've done in the past for the user. The only real difference is the mind set required to build such an application.

Of course, there are some differences that you do have to take into account that have little to do with the application itself. The most important difference is the amount of security required to ensure secure communications. Obviously, if you can get onto the network from a remote location, someone with enough tenacity to break any security measures you have in place will be able to gain access to the network as well.

While it's important to ensure that you have proper login security and that you encrypt the data before transmitting it, make sure you take a proactive approach to managing the network as well. For one thing, assume that someone will eventually break into the network, rather than the opposite. It'll definitely help if you keep good logs of network activity in secure locations and create administrative tools that help you detect break-ins. Never assume that remote access is anything but a non-secure method of working with the network. Build the tools that you want to use from a remote location with this limitation in mind.

# Chapter 17: Building a Help File

# Overview

Most developers hate writing documentation, yet documenting your application is a necessary and important task. If you think about it for a few seconds, the help file that comes with your application is just as important as the application itself. Are the users really going to care about that nifty new sort routine you added to the program if they can't figure out how to use the program? What about all those new features you added—will the users really care if they can't find them? Help files should be as well-constructed and easy to use as your application.

You'll spend some time writing help files—there just isn't any way around it. The bigger your application, the larger and more complex the help file you'll need. In fact, a good rule of thumb is to allocate one help file development hour for every four programming hours. You might be able to get by with less than that, but not much less. The nice part about creating a good help file is that you can use it as the basis for the application's manual. Some people I know use a single file for both purposes.

+   **Browser Alert** Do you need help creating help files? This chapter will answer the major questions, but you may need assistance from other programmers. Developers discuss help files in all the places we've talked about so far. For example, you'll want to look at the