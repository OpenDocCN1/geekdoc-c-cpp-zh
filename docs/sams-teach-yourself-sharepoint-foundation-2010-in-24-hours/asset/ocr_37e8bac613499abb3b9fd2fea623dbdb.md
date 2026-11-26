WSS 3.0 didn't have so wasn't a full replacement for that product. However it could be added to it.

The reason that Figure 13.9 looks like a SharePoint screen is that Search Server Express 2010 is a SharePoint product. (So, yes, you can just install it and you have installed SharePoint).

Let's now go back to our installation. Because Search Server 2010 Express is a SharePoint product, the hardware and software requirements and the software prerequisites are the same as they were for SPF 2010.

When installing always play it safe and never assume anything. In this case my tests showed that installations done without doing Install Software prerequisites looked fine, until I had created a new Search site and tried to search. Then it didn't work. Don't do as I did (once!)--don't skip the install software prerequisites step.

+   6. Click Install Software Prerequisites. Accept all the screens that follow until the process is complete and you are back at Figure 13.10.

+   7. Click Install Search Server Express.

+   8. Click Continue after accepting the typical licensing requirement that follows. The File Location page follows (see Figure 13.11).

![](bbox=[0.25, 0.6, 0.65, 0.85])

FIGURE 13.11 The File Location page

+   9. Click Install Now to accept the standard locations.