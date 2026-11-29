
## Chapter 13: Attributes and Visual C++ Programming

### Overview

Visual C++ .NET includes a new feature called attributed programming. Developers have many reasons to use attributes—most notably as a means for describing code in a way that other developers can understand with ease. In some respects, attributes are an extension of what Visual C++ developers already do in the IDL files for an application. The difference is that, with attributed programming, the developer performs tasks within the code file, rather than a separate IDL file. Attributes are also more powerful than IDL entries of the past. You use attributes to control the application, the compiler’s behavior, and optional environmental behaviors.

So, why is this feature so important? Imagine writing the components you always have in the past, but with as little as 25 percent of the code you use today. Less code means fewer potential errors and a shorter development time. Programmers from all walks of life are finding they have a hard time meeting delivery dates given shorter deadlines and increasing application complexity. Any technology that promises to reduce development time using a tool that you’re already familiar with is a welcome relief. As you’ll see in this chapter, attributed programming is the must-have feature for Visual C++.NET. Other improvements to Visual C++ will provide incremental speed increases—only attributed programming promises to reduce development time by an order of magnitude.

We’ll look at attributes in detail in the following sections. The beginning of the chapter will cover a combination of usage and theory topics, such as why you’d want to use attributes in your next application. The theory sections will tell you about the various attributes and provide some code snippets showing their use. The “Working With Attributes” section contains two component examples that rely on attributes. In addition, one of the component examples will use managed (in contrast to unmanaged) coding techniques. Finally, we’ll discuss how you can avoid problems when using attributes in your next project and how attributes work within the debugger.

> **Tip**
> 
> Attributes represent a new and interesting way to produce application code quickly and with fewer errors. However, they also represent an unknown for many developers, which means the learning curve will be high. If the content of this chapter whets your appetite for updated information, you may want to look at Microsoft’s white papers at http://msdn.microsoft.com/vstudio/nextgen/technology/introcom.asp. As attribute use evolves, it’s almost certain that Microsoft will provide additional information about this site.

### Why Attributes?

One of the main problems that developers want to avoid today is added complexity. The development environment of today is much more complex than even a few years ago. Developers will likely design an application to perform more tasks using multiple single-task components, and they’ll find they must create these applications in a shorter time. Anything that adds complexity to an already complex environment is unwelcome, to say the least.

It’s important, therefore, to understand how using attributes can save development time, make debugging easier, and shorten the update cycle. The following list will help you understand how you can use attributes to reduce application complexity. Although the use of attributes means learning yet another programming concept, the effort is well worth the benefits that you’ll gain.

- **Easier to read** Attributes makes it easier for developers to understand code created by others. In actuality, there's less code—you'll see only the important code, not the glue code of the past. The reduced level of glue code allows other people to concentrate on the important elements.
- **More efficient code** Using attributes helps the compiler to make specific types of optimizations. The result is code that runs faster and consumes fewer resources. There isn't any real magic in this case. You could compare attributes to macros to an extent—the optimization comes from using code that's already debugged and written efficiently.
- **.NET framework access** You must use attributes to switch between managed and unmanaged code. Remember that only managed code has access to .NET Platform features—an important consideration for new application development.
- **Quicker development** Using attributes enables developers to write code faster. An attribute can replace some of the code that developers currently use to get around problems in the Visual C++ environment.
- **Reduced debugging time** Attributes can act as hints about the normal or anticipated operation of an application. Knowing the expected behavior can significantly reduce debugging time.
- **Custom attributes** You can also create custom attributes to define specific Visual C++ actions. Using custom attributes enables you to automate repetitive tasks. However, at the time of this writing, creating attributes using Visual C++ is an error-prone process that can be done only with managed code. Creating custom attributes in other .NET languages such as Visual Basic is easier.

### Understanding the Attribute Types

Attributes fall into categories. It's important to know that each attribute affects application functionality at a specific level. For example, some attributes affect the way the compiler looks at the code during the compilation process. Attributes can allow certain types of optimizations to occur that the compiler may not normally use. They can also prevent inadvertent bugs by shutting off compiler optimizations in areas where the optimization may have unexpected results. With this in mind, let's look at the various kinds of attributes that the latest version of Visual C++ will place at your disposal.

### ATL Server

These attributes affect the new ATL Server classes included in Visual Studio .NET. An ATL Server class helps you create Web applications, Web services, Web clients, message queuing-enabled applications, cryptographically protected applications, Simple Mail Transfer Protocol (SMTP) clients, and other server-side applications. In some respects, you can equate the ATL Server classes to a new form of COM+ programming. These classes enhance the ability of the developer to create distributed applications. For example, with the addition of a simple attribute, you can tell the server that an ATL component is able to handle HTML requests, as shown here:

```
[ request_handler( name="MyRequestHandler" ) ]
class CMyClass
{
    void MyMethod(void);
};
```

Note that the request_handler attribute can include up to two optional parameters. The first is the name of the request handler. If you don't specify a name, Visual C++ automatically assumes you want to use the class name. In this case, the name of the request handler is MyRequestHandler. The second parameter is the Service Description Language (SDL) entry. You won't need to provide this parameter unless the class in question also provides SOAP handling capability.

As you can see, the main purpose of this attribute type is to add distributed application handler support not available in previous versions of Visual C++. You'll use these attributes when working with SOAP, in most cases, but you can use them for something as simple as a specialized HTML parser. Of special interest is the inclusion of performance monitor attributes that allow you to create counters with far less code and fewer headaches. Table 13-1 contains the entire list of attributes of this type. In most cases, you can't combine these attributes to attain special effects. However, be aware that you may need to use special parameters, like the SDL in our example, to achieve the desired results.

| Attribute | Description |
| :--- | :--- |
| perf_counter | Adds performance monitor counter support to a class member variable. The parameters for this attribute include the counter name, help string, type, scale, and size. |
| perf_object | Adds performance monitor object support to a class. The parameters for this attribute include the number of instances that you want to allow and the CPerfMon class to which this object applies. |
| perfmon | Adds performance monitor support to a class. There are only two parameters for this attribute. The first is the name of the performance monitor object, while the second determines if the object is registered. |
| request_handler | Exposes a class as an ATL Server request handler. Allows the class to handle HTML requests. As previously mentioned, this attribute accepts two parameters—the name of the handler and the SDL entry used for SOAP processing. |
| soap_handler | Exposes a Web service class as an ATL Server request handler. Allows the class to handle SOAP requests through HTTP. This attribute accepts three parameters as input. The first is the name of the Web service, the second is the XML namespace used to identify the Web service, methods, and data. The third is the protocol used to access the Web service—"soap" is the only acceptable value as of this writing. |
| soap_header | Maps a member of a Web service class to a SOAP header. The two parameters for this attribute are "name" and "required." The name parameter determines the name of the SOAP header. The required parameter determines if this is a required SOAP header. |
| soap_method | Exposes a Web service class member as a public SOAP method. The only parameter for this attribute is the name of the method. |
| tag_name | Allows a request handler method to act as a replacement for a method associated with an HTML tag name. There are only two parameters for this attribute. The first is the name of the tag name replacement handler, while the second is the name of a method used to parse data for the tag name replacement handler. |
