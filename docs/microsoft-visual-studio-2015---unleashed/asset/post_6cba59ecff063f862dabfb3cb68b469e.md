
the page as it shrinks.

- Line 42—Marks the <div> that contains the collapsed navigation items. This includes the list of items (line 44) and the Login link (line 50).
- Line 44—Marks the actual navbar list of navigation elements.

These styles allow you to show and hide navigation elements as the screen size changes. Refer to Figure 18.11 to see the navigation in full view. Figure 18.8 shows the navigation collapsed inside the hamburger menu with the application name still displayed. Clicking the menu icon shows the menu, as demonstrated by Figure 18.13.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_880_0.png)

FIGURE 18.13 The navigation collapsed and toggled opened for a smaller screen.

## More Info

There is more you can do with Bootstrap, including supplying icons for navigation drop-down menus for various top-level fonts, and more. You can find details at http://getbootstrap.com/components

## Bootstrap Components

The navbar discussed in the prior section covers just a few of the components available to developers. Bootstrap uses standard HTML markup with CSS classes to make your page visually appealing and responsive. Buttons, drop-downs, input groups, alerts, panels, progress bars, and more. We cannot cover them all. The following provides a brief overview of a few components to give you an understanding of how to use them. The examples that follow are used to style the Web Site template. Figure 18.14 shows a page like this by default. As we proceed along, you

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_881_0.png)

FIGURE 18.14 The default looks of the styling

## Chapter 19. Building and Consuming Services with Web API and WCF

- Service Fundamentals
- Use ASP.NET Web API to Build HTTP Services
- WCF Service Applications

Services have transformed the way we think of the Web and how we leverage it to build software. Prior to services, the Web was mostly a means to deliver content across platforms with low deployment costs. Of course, that was a huge deal (and remains so) for Internet websites and applications. Services, however, have harnessed the power and ubiquity of the web to change the way software is written. For example, it is common for developers to write rich, native clients on tablets, phones, and gaming consoles that leverage the Web via services. Services enable software that is highly distributed, interactive, and always available while making use of a device’s power to render a great user experience.

At their core, services represent an interface (or set of methods) that provides black-box-like access to shared functionality using common formats and protocols. By this definition, a service should be loosely coupled with its clients and work across boundaries. These boundaries have, for a long time, prevented the true promise of reusable application components such as services. By working across boundaries such as process, machine, language, and operating system, services can truly be leveraged by the many potential clients that an organization might have today and tomorrow.

Visual Studio 2015 enables developers to create services that enable cross-platform applications and integration. In this chapter, we cover the two primary service technologies built into Visual Studio: the ASP.NET Web API (application programming interface) for creating Hypertext Transfer Protocol (HTTP) services and the Windows Communication Foundation (WCF) technology for building services that work over the Web, a network, or a related endpoint.

### Service Fundamentals

A service defines a contract between a calling client and the service itself. In English, this contract states something like this: “If you send me data in this format, I will process it and return you the results in this other format.” The format of this data and the communication parameters of these calls are based on open standards (such as HTTP, XML, JSON, SOAP, and WSDL). These service standards apply across technology boundaries and therefore make services attractive for exchanging data between heterogeneous environments.

To frame the benefits of services, it can be helpful to think of them within the context of the problems they were designed to solve. For example, many large companies have multiple applications that need to access and update similar information. They might, for instance, rely on customer data records inside a customer relationship management (CRM) system, an order-processing application, a logistics tool, an enterprise resource planning (ERP) system, and a reporting package. In this case, the customer record is duplicated per system. This means the data may be contradictory (or out of date) in any one system. Companies might have band-aids in place, such as batch processing that tries to keep the data in sync on a regular basis. Figure 19.1 illustrates this problem example.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_931_0.png)

FIGURE 19.1 Heterogeneous applications often share data and have similar needs around that data. Nightly batch processing to update data across applications is not the best way to solve this dilemma.

What's worse, a company might have multiple systems that offer the same functionality (such as two CRM systems). This can happen if the company has grown through acquisition and merger activities or if each department has chosen its own technology. In fact, even if a company wrote all these applications from scratch, you often see duplicate (or similar) code in each application for doing the same thing. This code, of course, has to be maintained, and changes to it can often have unintended consequences on the other systems.

These problems are what service-oriented solutions are intended to solve. Consider that each of the applications in the earlier example might work on different servers running different code on different operating systems. They often even have different database technologies. Therefore, a reusable component that could be plugged into each application could not be easily created. Even if it did, the need to centralize this information into a common view would still exist. For example, an update to a customer record in one system needs to somehow be recorded in the other systems.

What is required to solve this problem (and problems like it) is a common shared interface into a centralized view of the data (in this example, customer data). This interface should be able to work across application boundaries such as protocols, data types, and processes. Architects recognized this problem but did not see a viable solution until the advent of the Web. With web technologies, the HTTP protocol was ubiquitous. Servers could talk to each other. Then along came the XML standard for describing messages and later the more lightweight JavaScript Object Notation (JSON). With a ubiquitous protocol such as HTTP and standard message formats like XML and JSON, applications running on different platforms had a way to communicate.

### Why ASP.NET Web API and WCF

Before comparing the technologies of ASP.NET Web API and WCF, it is important to understand there are actually two styles/standards for creating web services: REST (Representational State Transfer) and SOAP/WSDL. The latter was the original standard on which web services were built. However, it was difficult to use and had bulky message formats (like XML) that degraded performance. REST-based services quickly became the alternative. They are easier to write because they leverage the basic constructs of HTTP (GET, POST, PUT, DELETE) and typically use smaller message formats (like JSON). As a result, REST-based HTTP services are now the standard for writing services that strictly target the Web.

ASP.NET Web API is Microsoft’s technology for developing REST-based HTTP web services. (It long ago replaced Microsoft’s ASMX, which was based on SOAP/WSDL.) The Web API makes it easy to write robust services based on HTTP protocols that all browsers and native devices understand. This enables you to create services to support your application and call them from other web applications, tablets, mobile phones, PCs, and gaming consoles. The majority of applications written today to leverage the ever-present Web connection use HTTP services in some way.

That said, communicating across the Internet is not always the most efficient means. For example, if both the client and the service exist on the same technology (or even the same machine), they can often negotiate a more efficient means to communicate (such as TCP/IP). Service developers found themselves making the same choices they were trying to avoid. They now would have to choose between creating efficient internal services and being able to have the broad access found over the Internet. And, if they had to support both, they might have to create multiple versions of their service or at least separate proxies for accessing their service. This is the problem Microsoft solved with WCF.

With WCF, you can create your service without concern for boundaries. You can then let WCF worry about running your service in the most efficient way, depending on the calling client. To manage this task, WCF uses the concept of endpoints. Your service might have multiple endpoints (configured at design
