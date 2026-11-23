
You should be directed to the newly created TestPage.aspx. Once there, click the Add a Web Part link in the main body of the page, select the Custom Category and the Contacts Editor Part in the ribbon, and click the Add button (see Figure 24-28). Click the Stop Editing button in the ribbon and the page with your Web Part will be added (you may need to refresh the page for the data to be populated). The final page should look similar to that shown in Figure 24-29.

![](img/855329d412afe94041d9d66af91073f1_881_0.png)

## FIGURE 24-28

![](img/855329d412afe94041d9d66af91073f1_881_1.png)

## FIGURE 24-29

## SUMMARY

At this point, while you may not be an expert SharePoint developer, you should understand the important foundational concepts and have enough of a familiarity with the tools in Visual Studio 2010 to continue your own exploration of the subject.

SharePoint development is not as easy to pick up as ASP.NET. There are many quirks and oddities that will have you pulling your hair out at times. Fortunately, the platform and the tools in Visual Studio have matured to the point that many of the issues faced in the past have been addressed or can easily be avoided.

As someone who has gone through the learning curve, I cannot stress enough how important it is to learn the fundamentals. This chapter covered Features, Solutions, and deployment but there is much more to learn. Site columns, content types, field types, master pages, list and site definitions, event handlers and more still await you. The investment in learning these concepts will pay off many times over when architecting, developing, and debugging your SharePoint applications.

For more information on this subject, be sure to check out Professional SharePoint 2010 Development (Rizzo et al. Wiley, 2010).

## PART V

## Libraries and Specialized Topics

- CHAPTER 25: Visual Studio Tools for Office
- CHAPTER 26: Windows Workflow Foundation
- CHAPTER 27: Localization
- CHAPTER 28: Com-Interop
- CHAPTER 29: Network Programming
- CHAPTER 30: Application Services
- CHAPTER 31: Assemblies and Reflection
- CHAPTER 32: Security in the .NET Framework
- CHAPTER 33: Parallel Programming Using Tasks and Threads
- CHAPTER 34: Deployment

## 25

## Visual Studio Tools for Office

### WHAT YOU WILL LEARN IN THIS CHAPTER

- VSTO releases and Office Automation
- Office business application architecture
- VBA-VSTO interop
- Creating a document template (Word)
- Creating an Office add-in (Excel)
- Outlook form regions

This chapter introduces the Visual Studio Tools for Office (VSTO) project templates. VSTO was originally available as an add-in to Visual Studio for several releases, and then became part of the core product with Visual Studio 2008. Visual Studio 2010 continues to include it as part of the standard installation of all versions of Visual Studio Professional and above. The VSTO package isn’t so much a set of new menus as it is templates and DLLs that enable you to integrate custom business logic into Microsoft Office products.

VSTO was somewhat neglected in the .NET development world prior to Visual Studio 2008. The main Office client applications that most people think about targeting, Word and Excel, have supported customization through Visual Basic for Applications (VBA) since long before .NET. Visual Studio 2008 expanded the list of supported applications, and support for customization of the full Office System, including SharePoint, continues with the latest version of Visual Studio, which enables full-featured Office Business Application (OBA) development.

This chapter focuses on using Visual Studio 2010 with the Office 2010 Beta — the existing code demos for Office 2007 released with Professional Visual Basic 2008 are still functional with Visual Studio 2010 and available as part of the code download. In addition to introducing you to the role of the VSTO family of tools, this chapter demonstrates three different implementation examples. Everything covered in this chapter can be targeted at both Office 2007 and Office 2010.

VSTO is available as part of Visual Studio 2010 Professional and is focused on enabling you to move from a goal of “this project will create a custom grid with the following capabilities” to a goal of “this project will enable users to leverage Excel 2007/2010 and surface our business application data in the robust Excel table management system, where users can customize and save the data back into our custom line-of-business data store.” Developers and customers often talk about how nice it would be to embed Excel in their application. Now, as you’ll see in this chapter, the real solution is the reverse — your application can be embedded in Excel.

### EXAMINING THE VSTO RELEASES

With Visual Studio 2005, the VSTO package was available as an add-in to Visual Studio. VSTO has been around since early in the .NET tools life cycle. That original package targeted Office 2003, which was the most recent version of Office at the time Visual Studio 2007 was released. There were five templates, two each for Word and Excel document-level customizations and then a single template for creating Outlook add-ins.

With the release of Office 2007, Microsoft provided an update to the Visual Studio 2005 environment called VSTO 2005 SE, where SE stood for Second Edition. This update essentially enabled VSTO to access some of the same templates for Office 2007; however, access to other features, such as the Office 2007 Ribbon, was limited in this set of tools. The requirement to manually create and edit an XML file to define a custom Ribbon bar made approaching this requirement somewhat intimidating. However, VSTO 2005 SE was just an interim release until the VSTO team could put together a more complete package for Visual Studio 2008.

With the release of Visual Studio 2008, the number of available options enabling you to extend the standard features of Office VSTO expanded. This continues with the release of Visual Studio 2010, although with Visual Studio 2010 the templates targeting SharePoint have been moved out of the Office category and into a new SharePoint category. Note that for Office 2003 support, you need to continue to leverage Visual Studio 2008.

### Office Automation versus VSTO

In any discussion of VSTO, it's important to distinguish between Office automation and VSTO. Office automation is a term that actually refers to the capability to create a custom application that references Word or Excel or some other Office application. In this case, the user of your custom application can start and send data to your application. This type of automation does not necessarily involve VSTO or VBA.

Office automation relies on the custom application having a reference to Office and then sending information into or retrieving information from that application without Office being customized. This type of automation leverages COM-based interop to the Office components and doesn't fall into the same category of application as VSTO. A VSTO application is one in which the actual Office application is aware of and connected to the custom logic. Thus, when a user of an application that supports Office automation wants to retrieve data from an Excel spreadsheet, that user exits Excel, goes to that custom application, asks it to connect to the currently running instance of Excel, and attempts to retrieve the data. This type of automation tends to treat Office as more of a black box.

VSTO applications are built into Office. They can and do display UI elements directly within applications such as Word, and they can and do leverage the same automation elements and interop assemblies that Office automation clients leverage. The key difference is that VSTO applications are directly integrated with the application process (threads) and have direct access to UI elements that are part of the application.

### PIA-Free Deployment

One of the key new features related to Visual Studio 2010 and .NET Framework 4 is support for assemblies that don't require Primary Interop Assembly (PIA). A PIA encapsulates the metadata that defines the .NET types needed to take an external and often COM-based interface and expose that interface within .NET. Traditionally, to work with VSTO you were required to ensure that the client would have the appropriate PIA for the targeted version of Office.

Visual Studio 2010 makes this unnecessary. Instead, when you reference an Office assembly such as those used in VSTO, you can choose to have Visual Studio generate those portions of the PIA that you actually reference as part of your assembly. Thus, instead of needing to ship and reference an external assembly to get the metadata that defines the Office interfaces, you can now have that metadata embedded into your executable. The result is a smaller package for deployment, as it is no longer necessary to ship the entire set of PIA assemblies with your application.
