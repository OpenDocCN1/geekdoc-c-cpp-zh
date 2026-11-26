
If SharePoint is being used as a search solution for content outside SharePoint, are service accounts created for SharePoint to access the external data? Do any network changes need to be made to allow the SharePoint system to access the other data?

Capacity planning and the use of SAN and hierarchical storage management (HSM) storage should also be considered from a number of angles. In many organizations SAN space needs to be requested with a longer lead time than other resources and should be considered as part of deployment planning and scheduling. The intended use of the platform may influence the capacity plan; if specific document or records management solutions are being planned, they will require more drive space. It ultimately requires more disk space to store a file in SharePoint than on the file server due to the way it is stored, usually in a SQL table itself.

Assuming that a cloud or hosted environment is not being used, it should also be decided whether virtualized or physical servers will be used. SharePoint supports virtualization, so the decision is typically left to the organizational strategy recommendations. In many cases the SQL server is the last server to be virtualized, though performance of the latest generation of software and hardware seem to make a virtualized SQL environment acceptable. It all comes down to whether or not performance standards can be met.

Regardless of the use-case, there will be a test or stage environment that as accurately as possible reflects the production environment. Administrators may want to test anything that can affect the platform's functionality and stability — anything from DNS settings, load balancers, and IIS settings to software patches, security settings, and custom solutions. The stage environment may be on the same domain or a different one, depending on the types of changes that need to be tested or how strict corporate policies are for isolating production data.

## PowerShell

PowerShell is a scripting language built on and tightly integrated with the .NET platform. Microsoft has positioned PowerShell as the primary method for managing SharePoint, as it has for other platforms such as SQL Server and Exchange, by producing a large number of cmdlets (or command-lets) for administrators to use. The basics of PowerShell are a must-have skill set for SharePoint administrators and developers, starting with the 2010 platform.

You can find a detailed list of SharePoint cmdlets by using the following command in the SharePoint 2010 Management Shell:

```
Get-Command -PSSnapin "Microsoft.SharePoint.PowerShell" | select name, definition | format-list > C:\SP2010_PoSh_Cmdlets.txt
```

PowerShell can be used for any number of activities, which can include, but are certainly not limited to:

- Installing and configuring a SharePoint farm: Scripting a production installation allows for a predictable and reproducible environment that can be useful for building consistent environment between stage and production, or be used as part of a disaster recovery process to rebuild servers. It can also be used to rebuild development environments quickly when you need to produce clean environments for testing.
- Installing and deploying solutions and features: Any custom solution should be deployed using a script for consistency and predictability.
- Deploying updates
- Changing service accounts and/or passwords
- Moving, importing, or exporting data

## DEVELOPER PLANNING

One of the great features of SharePoint 2010 is its capability to be customized and extended. Although the broad feature set allows for a great deal of functionality out of the box, most every organization eventually wants to extend the platform to meet a requirement that just doesn't quite work the way the organization would like it to. This section covers some of the topics that should be considered before introducing customizations into the environment.

First of all, there are a lot of ways to customize SharePoint. As best they can, organizations need to provide guidance to their users and development staffs regarding what can and should be customized and how customizations are designed, developed, and deployed in the environment. The "what can and can't" part is used to set expectations with users so they understand why some things can't be done.

As discussed in a bit more detail later in this chapter, training for developers is very important. Developers may choose to utilize classroom courses or self-study resources. Many will rely on books (like this one), blogs, and other online resources.

Platform owners from both the business and technical sides need to determine whether they will build internal SharePoint resources or hire partners to do some of the work for them. Bringing in external help also usually means opportunities for the in-house folks to ramp up and use mentoring and knowledge transfer to bring your folks up to speed faster than they could manage by themselves. Whether or not there is local talent available to hire should also be a consideration.

### Development Standards

It's important for developers to define and follow consistent methods of development on the SharePoint platform, just as it is on other platforms. Ideally, project templates and code samples will be created that can be reused as much as possible. Similarly, the packaging of solutions and features should be consistent so that all developers can support each others' work. Finally, every organization should have a method of source control, in which any SharePoint customizations should also be managed.

Development should be done on an environment other than the production farm. Ideally, there should be separate development machines or environments for each developer. If more than one developer is working on the same effort, they'll need an environment where they can combine their efforts before promoting it further. There should be an environment where code can be deployed as a test run to production — some call it a "test," while others refer to it as a "stage." Finally, the same process used to deploy the customization to the test environment should then be used to deploy to production. Some organizations like to have a waiting period between when code is deployed to test and when it is rolled out to production, to further safeguard the production environment.

Specific standards get to be a bit trickier to nail down because so many kinds of customizations can be done. For example, aside from being deployed both by a solution and feature, a branding customization is going to be very different from a BDC connection to a database customization. Additional examples are highlighted throughout the rest of this chapter.

### Tools

The primary tools developers use with SharePoint are SharePoint Designer (SPD), Visual Studio 2010, and possibly a text editor. Each tool has its niche in the development process, with the line between SPD and Visual Studio moving back and forth depending on whom you are talking to. Some developers have found a good balance between the tools, whereas others have biases one way or the other, usually based on their individual skill set and comfort levels with each of the tools. Outside the standard tools, a range of utility applications is available as well, and some developers use these to enhance their workspace.

Other tools fall into something of a gray area for developers — areas where code can certainly be used, but doesn’t need to be. Applications like InfoPath fall into this category where simple digital forms can be created by end users dragging and dropping controls, but more complicated functionality requires development behind the scenes that quickly turns into efforts too complex to justify when better technologies or approaches are also available.

Finally, the reference material and sample code available online is extensive. Even Microsoft has already (early in the SharePoint product cycle) produced more content in MSDN and TechNet than it has in past versions of the product.

## INSTALLATION, CONFIGURATION, AND MIGRATION

Many organizations have existing pre-2010 SharePoint installations they want to migrate to the 2010 platform. A number of upgrade paths are available, each with its own pros and cons. This book won’t go into detail on the migration steps, but does review some of the topics that organizations should consider before proceeding with a migration effort.

### Migration Options

Two primary methods exist for migrating from SharePoint 2007 to SharePoint 2010: in-place and database-attach migrations. These are the approaches recognized and documented by Microsoft. Other variations and more manual and granular data migrations are possible, but are used in so few cases and in such specialized scenarios that they are not considered relevant methods.

The first step in preparing for an upgrade is choosing the appropriate migration approach. In some cases either approach may work just fine, in others there may be factors that eliminate one method or the other. If considering an in-place upgrade, is the hardware up to the requirements for 2010? In many scenarios this is not the case, which makes the decision easier for some.
