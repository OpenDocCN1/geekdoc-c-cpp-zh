# # 25

# # Visual Studio Tools for Office

# ## WHAT YOU WILL LEARN IN THIS CHAPTER

+   - VSTO releases and Office Automation
+   - Office business application architecture
+   - VBA-VSTO interop
+   - Creating a document template (Word)
+   - Creating an Office add-in (Excel)
+   - Outlook form regions

This chapter introduces the Visual Studio Tools for Office (VSTO) project templates. VSTO was originally available as an add-in to Visual Studio for several releases, and then became part of the core product with Visual Studio 2008. Visual Studio 2010 continues to include it as part of the standard installation of all versions of Visual Studio Professional and above. The VSTO package isn’t so much a set of new menus as it is templates and DLLs that enable you to integrate custom business logic into Microsoft Office products.

VSTO was somewhat neglected in the .NET development world prior to Visual Studio 2008. The main Office client applications that most people think about targeting, Word and Excel, have supported customization through Visual Basic for Applications (VBA) since long before .NET. Visual Studio 2008 expanded the list of supported applications, and support for customization of the full Office System, including SharePoint, continues with the latest version of Visual Studio, which enables full-featured Office Business Application (OBA) development.

This chapter focuses on using Visual Studio 2010 with the Office 2010 Beta — the existing code demos for Office 2007 released with Professional Visual Basic 2008 are still functional with Visual Studio 2010 and available as part of the code download. In addition to introducing you to the role of the VSTO family of tools, this chapter demonstrates three different implementation examples. Everything covered in this chapter can be targeted at both Office 2007 and Office 2010.

VSTO is available as part of Visual Studio 2010 Professional and is focused on enabling you to move from a goal of “this project will create a custom grid with the following capabilities” to a goal of “this project will enable users to leverage Excel 2007/2010 and surface our business application data in the robust Excel table management system, where users can customize and save the data back into our custom line-of-business data store.” Developers and customers often talk about how nice it would be to embed Excel in their application. Now, as you’ll see in this chapter, the real solution is the reverse — your application can be embedded in Excel.