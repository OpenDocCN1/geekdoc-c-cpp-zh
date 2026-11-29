
articles, links to other sites, a few examples, and a list of Microsoft Knowledge Base articles for ADSI specific topics. If you want to learn about Microsoft's view of ADSI, then check out the Active Directory Services Interfaces Overview site at http://www.microsoft.com/windows2000/techinfo/howitworks/activedirectory/adsilinks.asp.

Now that I've introduced you to ADSI, let's take a more detailed look. The following sections will help you understand what ADSI can provide in the way of programming support. We'll look at the actual mechanics of using ADSI in the next chapter.

## Working with a Common API

ADSI has some advantages besides working with Active Directory, if you take the Microsoft approach to performing tasks. Most organizations have more than one directory service structure in place. The three most common directory services are those used by the network, e-mail program, and groupware. If all of the directory service products in your organization conform to either the LDAP or NSPI standards, then you could use ADSI to manage them all. Of course, ADSI won't work in some situations because the product vendor didn't know about ADSI during development and didn't provide the required interface elements.

Note ADSI actually contains two levels of API support. The first level provides support for Active Directory structures that can support automation. The COM components that provide access to these structures are accessible from just about any language, as long as the language supports automation. This includes support for Java, Visual Basic, VBScript, JavaScript, and ASP. Administrators also obtain this level of support through a standard MMC snap-in. The second level of support is for structures that can't support automation. To gain access to this second level of support, you must use a programming language like Visual C++.

So, how does Microsoft hope to get these third party directory services to work with ADSI? Most of the core logic depends on LDAP or NSPI, which are common standards for directory access. All a third party vendor really needs to do is to write an ADSI provider that allows directory services access through the components that Microsoft provides. That's why access to any directory service is theoretical at this point—Microsoft has to convince third parties to supply the required provider so you can gain access to these other directory services using one interface.

If Microsoft does successfully write ADSI providers themselves or convince third party vendors to perform the task, then you'll gain an important benefit. Any application designed to work with ADSI will also work with any directory service. In short, you could write a single application that would allow you to manage groupware, e-mail, and the network. What this means for developers is that you'll spend a lot less time writing the same application multiple times because the directory services API is different for each product that your company uses.

## Creating New Objects

Active Directory doesn't limit you to the objects that Microsoft provides for ADSI. You can write new objects that extend the tasks that ADSI can perform. In some respects, this means you can write your own customized programming platform. Of course, accessing the directory database won't be a problem because ADSI supports OLE-DB.

ADSI also divides the kinds of objects that you can create into two categories. *Container objects* can act as objects. However, in most cases, they hold other objects and help you interact with those objects in a consistent manner. *Leaf objects* are stand-alone components designed to perform a single task.

## Working with Namespaces

Every object on a network has to have a unique identification. Depending on the directory service, this identification method might look similar to the method you use to access a file on your hard drive. However, most namespaces use the X.500 standard for naming, which consists of object type definitions, followed by the object type value. Here's an example:

```
CN=John;OU=Editorial;O=NewMagPub
```

In this example, John is the object that we want to work with. CN stands for the context name. John is located within an organizational unit known as Editorial, which is part of an organization called NewMagPub. As you can see, this method of accessing a particular object on the network is very easy to understand and use.

ADSI doesn't support every namespace, but it does support four of the most common namespaces: Active Directory services (ADS://), LDAP (LDAP://), Windows NT/2000 (WinNT://), and Novell Directory Services (NDS://). Notice that this namespace convention looks like an URL. You'll find the namespace ends up looking like an URL because of the DNS support that Active Directory provides. In fact, this is one of the reasons that Microsoft makes it so easy to find the fully qualified DNS name for the resources on your network.

## Working with the Active Directory

Active Directory is a complex part of Windows Server. You must consider database elements, interaction with other directory services, management issues, and even a new set of programming features implemented by the COM components that make up ADSI. This section discusses the programming considerations for Active Directory. The fact that we're managing a large distributed database changes the entire picture for the programmer. You need to consider programming requirements that other kinds of applications don't even touch. For example, how do you create a connection to an object that may reside in another city or country? Because Active Directory replicates all of the data for the entire database on each domain controller, access is faster, but replication can work against you when it comes to recording changes in the schema or object attributes.

One of the most important tools for working with Active Directory is the ADSI Viewer. This utility enables you to find data elements within the database. In addition, many developers use it to obtain the correct syntax for accessing database elements within an application.

We'll discuss three important programming considerations in this chapter. The following list tells you about each concern:

- **Security** Security is always a concern, especially when you're talking about the configuration data for a large organization.
- **Binding** Microsoft calls the process of gaining access to Active Directory objects *binding*. You're creating a connection to the object to manipulate the data that it contains.
- **Managing Users and Groups** One of the main tasks that you'll likely perform when working with directory objects is modifying the attributes of groups and users. Even if your application doesn't modify users or groups, you'll interact with them to determine user or group rights and potentially change those rights.

## ADSI Viewer

The Active Directory Services Interface (ADSI) Viewer enables you to see the schema for Active Directory. The schema controls the structure of the database. Knowing the schema helps you to work with Active Directory, change its contents, and even add new schema elements. In order to control the kinds of data stored for the applications you create, you must know the Active Directory schema. Otherwise, you could damage the database (given sufficient rights) or at least prevent your application from working correctly.

Note You'll find the AdsVw application in the \Program Files\Microsoft Visual Studio .NET\Common7\Tools\Bin folder. This folder contains many of the other utilities we use throughout the book.

When you first start ADSI Viewer, you'll see a New dialog box that allows you to choose between browsing the current objects in the database or making a specific query. You'll use the browse mode when performing research on the Active Directory schema structure. The query approach provides precise information fast when you already know what you need to find.

In most cases, you'll begin your work with Active Directory by browsing through it. This means you'll select Object Viewer at the New dialog box. Once you do that, you'll see a New Object dialog box like the one shown here.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_141_0.png)

This figure shows a sample Ads Path entry. You'll need to supply Active Directory path information, which usually means typing LDAP:// followed by the name of your server (WinServer in my case). If you're using Windows 2000 to access Active Directory, you'll want to clear the Use OpenObject option.

Once you've filled in the required information in the New Object dialog box, click OK. If you've entered all of the right information and have the proper rights to access Active Directory, then you'll see a dialog box like the one shown in Figure 5-3. (Note that I've expanded the hierarchical display in this figure.)
