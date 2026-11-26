
SPF 2010/Office combination are equivalent to those provided for a WSS 2.0/Office 2003 combination.

> There is little point in rushing an upgrade to SPF 2010 from (say) WSS 3.0 if all you are interested in is Office/SharePoint interaction; if you are forced to keep your client systems at Office 2007 level; and if you are prepared to sacrifice the administration improvements in SPF 2010. It should be noted that there are a lot of “ifs” there, though.

Another thing that is relevant in connection with the combination of Office and SharePoint is that in most cases this combination works identically whether the SharePoint system in use is the full product (SPS 2010) or the free SharePoint (SPF 2010). If you are, for instance, storing your Outlook attachments in a SharePoint site so that readers of your email always see the latest copy of the attached document (and not simply the version that was current at the time you sent the email), it makes no difference whether the SharePoint system you store it in is SPF 2010 or SPS 2010. It does however make a difference if you use Outlook 2010 or Outlook 2007 because inexplicably this function is no longer present in Outlook 2010.

> It’s always been the case that the best interaction between Office and the latest version of SharePoint is through the use on the client of Office products of the latest generation. Development of SPF 2010 and Office 2010 has been parallel and on the same time scale, thus any new features in the SPF 2010/Office 2010 combination are available only if the Office on the client system is Office 2010.

On the other hand, if you attend presentations of SharePoint 2010 at Microsoft or some other software vendors, you are often shown functionality that is only in the most expensive version (Enterprise Edition) of the SharePoint Server 2010 product. Usually there is no mention of any such restriction, so you should be wary of making a decision on which SharePoint product is the right one for you based on such a presentation. Often there is only one “nice-to-have” function that is the sole “reason” for you paying double CAL charges (charges per user) than if you had selected SPS 2010 Standard Edition, and you need to be fully aware of this before making a decision.

A cost/benefit study might also show that most of the functionality you need is available in the “free” SPF 2010 version and that a good part of the additional functionality you need could be added with SharePoint Designer 2010 or maybe even with Visual Studio 2010. There is no point in paying for bundled software (and SPS 2010 is in effect SPF 2010 plus bundled software) if you don’t really need it.

By concentrating on SPF 2010, this book gives you a good idea of to what extent that product alone (with, if necessary, some customization) can solve your problems.

## Why Does the Book Include Installing SPF 2010?

Finally, a word on why the book includes an hour on Installing SharePoint Foundation 2010 (Hour 2).

> Search Server 2010 Express is installed as an addition to SPF 2010 in Part II, “Search.”

You might already have a SharePoint 2010 site (either SPS 2010 or SPF 2010) that you can use. This can enable you to follow most of the book and discover some of the functions of SPF 2010 (and SPS 2010). However, what the company site will not, in most cases, let you do is to administrate the site—if you already have administrator rights on a SPS 2010 system, it’s a bit late for you to be reading this book. Yet only by administrating the site and having full rights to create and change things using SPD 2010, for instance, can you get a proper feel for what is possible.

Once I decided that installation needed to be included, I also needed to decide just how much time should be spent on it. The decision I made was that as this is a SharePoint book, the assumption will be made that a suitable operating system has been installed already. I will make a few comments on what changes might be made after installation of the operating system and prior to the installation of SPF 2010, but the installation of SPF 2010 is the essential part of Hour 2, not the operating system on which it is installed.

I also decided that although it is possible to install SPF 2010 directly onto Windows 7, I would not do so for the book as it is not the kind of environment that anyone other than a low-level developer is likely to use in real life. So instead I assume that a suitable form of Windows Server 2008 has been installed.

The recommendation is to do this installation in a Virtual Machine (VM) system both because then you can still run Windows 7 as your main operating system (with the VM system running “under it”), but also because using a VM system means that you can make copies (typically snapshots) as you go along so that you have a place to go back to if you find yourself experiencing problems.

These days, even reasonably priced notebooks come with 4GB of main memory, which is more than you need to run both your Windows 7 environment and SPF 2010 in a virtual machine.

The “By The Way” sections that follow are the result of my personal experiences—now and over the years.

At the time of this writing, only HP notebooks among the cheaper notebook models have the possibility to have a maximum of 8GB. Others are already at the maximum 4GB.

Make sure that the Virtual Software you can use can support 64-bit operating systems. At the time of writing, the latest version of Virtual PC did not do so. What did was VM Workstation, and if that is too pricey for you, Parallels (the “for Windows” or the Mac versions) also supports 64-bit operating systems and costs less than $100. Look too for trial versions of the operating system that are typically for 6 months for server operating systems as compared to the 30-day limit for the trial version of VM Workstation that might well be a stretch for working through this book. As for the VM Fusion versus Parallels for the Mac question, I’ve found my SPF 2010 VMs in Parallels to be snappier on my 2x6GB-memory MacBook, and this outweighs the advantage given by using the same environment copy in VM Fusion that I use in VM Workstation. With 4GB main memory and thus a more modern MacBook, things might be different. Finally you may see a “requirement” that the SPF 2010 requires four-core systems. This is totally untrue. Two-core systems work well enough, and they don’t even need to be the fastest processors. When creating this book, I used a two-core middle-of-the-road processor with no problems.

## Summary

This hour briefly outlined the two different SharePoint lines and an equally brief introduction to the names that were used for them since version 1. A section covered some of the products that you can use to add functionality to SPF 2010 or to amend the built-in functionality. Finally, there was a section on why the book includes an hour on installing SPF 2010.

## Q&A

Q. I saw something at a Microsoft presentation that I can’t see in the copy of SPF 2010 that I installed. Where is it?

A. Several different versions of SharePoint 2010 exist. The Wow! functions that Microsoft often demos are found only in the most expensive version. Visio Services, for instance, is available only if SPS 2010 Enterprise version is installed.

Q. I have some WSS 3.0/MOSS 2007 sites I need to maintain. Why can't I use SharePoint Designer 2010 to maintain them?

A. Until this version, it has always been possible to use the new version of SPD (or FrontPage) to maintain the back version of SharePoint, even though some of the new functions then weren't available for use. With the 2010 version of SharePoint, SPD 2010 supports only SPF 2010 sites. Officially this was so Microsoft could concentrate on producing quality software. In my view, doing so is inconsiderate of valid customer needs.

Q. What do I do if I want to use SharePoint Designer to support WSS 3.0 and SPF 2010 for the same client?

A. Microsoft recommends the installation on your client of the 32-bit version of SPD 2007 and the 32-bit client version of SPD 2010 (but not the 64-bit version). I—because of previous bad experience of mixing Office versions on client systems when used with SharePoint systems—suggest that you use two different client systems. An old spare machine can run SPD 2007, and the new one can run 64-bit SPD 2010 along with all your other Office 2010 applications. If you support users, you can find it useful to have a second client system that runs only Office 2007 level applications—and maybe even a third running only Office 2003-level applications!

## Workshop

## Quiz

- 1. Which is the free version of SharePoint 2010?
- 2. What is not free when using the free version of SharePoint 2010?
- 3. What is the main requirement for a VM system to run an SPF 2010 product?

## Answers

- 1. SharePoint Foundation 2010 (SPF 2010).
- 2. The operating system, and if a full copy of SQL Server is used, the SQL Server system.
- 3. It needs to support a 64-bit operating system.
