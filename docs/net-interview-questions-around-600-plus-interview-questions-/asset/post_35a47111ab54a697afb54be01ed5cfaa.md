
server. So for request1 it routes to server1, for request2 it routes to server2, for request3 it routes to server3, and finally request4 is routed to server4. So you can see because we have a web farm in place, server1 and server2 are loaded with two requests each rather than one server loading to full. One more advantage of using this kind of architecture is if one of the servers goes down, we can still run with the other server, thus having 24x7 uptime.

The routing logic can be a number of different options:

- Round-robin: Each node gets a request sent to it "in turn". So, server1 gets a request, then server2 again, then server1, then server2 again. As shown in the above figure.

- Least Active: Whichever node shows to have the lowest number of current connections gets new connections sent to it. This is good to help keep the load balanced between the server nodes.

- Fastest Reply: Whichever node replies faster is the one that gets new requests. This is also a good option—especially if there are nodes that might not be "equal" in performance. If one performs better than the other, then send more requests there rather than one that is moving slowly?

![](img/2f7f6d57daf7bad0a388e880ce82d059_148_0.png)

aspnet_wp.exe for IIS 5.0, w3wp.exe for IIS 6.0

**Figure 7.8: Without Web Garden**

Before we try to understand what a web garden is, let's try to understand how IIS handles processes: All requests to IIS are routed to “aspnet_wp.exe” for IIS 5.0 and “w3wp.exe” for IIS 6.0. In normal case, i.e., without a web garden, we have one worker process instance (“aspnet_wp.exe” / “w3wp.exe”) across all requests. This one instance of the worker process uses the CPU processor as directed by the operating system.

But when we enable a web garden for a web server, it creates different instances of the worker process, and each of these worker processes runs on a different CPU. You can see in the below diagram we have different worker process instances created which run on different CPUs.

![](img/2f7f6d57daf7bad0a388e880ce82d059_149_0.png)

**Figure 7.9: With Web Garden**

In short, we can define a model in which multiple processes run on multiple CPUs in a single server machine; this is known as a Web garden.

### (A) How do we configure “WebGarden”?

“Web garden” can be configured by using process model settings in “machine.config” or “Web.config” file. The configuration section is named <processModel> and is shown in the following example. The process model is enabled by default (enable=”true”). Below is the snippet from the config file.

```
<processModel
             enable="true"
             timeout="infinite"
             idleTimeout="infinite"
             shutdownTimeout="0:00:05"
             requestLimit="infinite"
             requestQueueLimit="5000"
             memoryLimit="80"
             webGarden="false"
             cpuMask="12"
             userName=""
             password=""
             logLevel="errors"
             clientConnectedCheck="0:00:05"
/>
```

From the above processModel section for web garden, we are concerned with only two attributes: “webgarden” and “cpuMask”.

webGarden: Controls CPU affinity. True indicates that processes should be affinitized to the corresponding CPU. The default is False.

cpuMask: Specifies which processors on a multiprocessor server are eligible to run ASP.NET processes. The cpuMask value specifies a bit pattern that indicates the CPUs eligible to run ASP.NET threads. ASP.NET launches one worker process for each eligible CPU. If webGarden is set to false, cpuMask is ignored and only one worker process will run regardless of the number of processors in the machine. If webGarden is set to true, ASP.NET launches one worker process for each CPU that corresponds to a set bit in cpuMask. The default value of cpuMask is 0xffffffff.

Below are detailed steps of how to implement a web garden:

- Click Start and then click Run.
- Type calc.exe and then click OK.
- Go to the View menu, click Scientific.
- Go to the View menu, click Binary.
- Use 0 and 1 to specify the processors ASP.NET can or cannot use.

Use 1 for the processor that you want to use for ASP.NET; use 0 for the processor that you do not want to use for ASP.NET. For example, if you want to use the first two processors for ASP.NET on a four-processor computer, type 1100.

- On the View menu, click Decimal. Note the decimal number.
- Open the Web.config or machine.config file in a text editor such as Notepad. The Web.config file is located in the folder where the application is saved.
- In the Web.config file, add the processModel configuration element under the System.web element. Before adding <processModel> to the Web.config file, the user has to make sure that the allowDefinition attribute in the <processModel> section of the Web.config file is set to everywhere.
- Add and then set the webGarden attribute of the processModel element to True.
- Add and then set the cpuMask attribute of the processModel element to the result determined in your calculation.

Do not prefix the number with 0x because the result of the calculation is a decimal number. The following example demonstrates the processModel element configured to enable only the first two processors of a four-processor computer.

```
<processModel
   enable="true"
   webGarden="true"
   cpuMask="12" />
```

Save the Web.config file. The ASP.NET application automatically restarts and uses only the specified processors.

### (B) What is the main difference between GridLayout and FlowLayout?

GridLayout provides absolute positioning for controls placed on the page. Developers that have their roots in rich-client development environments like Visual Basic will find it easier to develop their pages using absolute positioning, because they can place items exactly where they want them. On the other hand, FlowLayout positions items down the page like traditional HTML. Experienced Web developers favor this approach because it results in pages that are compatible with a wider range of browsers.

If you look into the HTML code created by absolute positioning, you can notice a lot of DIV tags. While in FlowLayout, you can see more use of HTML tables to position elements, which is compatible with a wide range of browsers.

## 8 .Net Architecture

### (B) What are design patterns?

Design patterns are recurring solutions to recurring problems in software architecture.

### (A) Can you list down all patterns and their classification?

> Note: This is an advanced question because anyone who asks to list down all patterns can only be crazy about what he is asking. But it is always a win-win situation for the interviewer.

There are three basic classifications of patterns: Creational, Structural, and Behavioral patterns.

### Creational Patterns

- Abstract Factory: Creates an instance of several families of classes
- Builder: Separates object construction from its representation
- Factory Method: Creates an instance of several derived classes
- Prototype: A fully initialized instance to be copied or cloned
- Singleton: A class in which only a single instance can exist

> Note: The best way to remember Creational patterns is by ABFPS (Abraham Became First President of States).

### Structural Patterns

- Adapter: Match interfaces of different classes.
- Bridge: Separates an object's interface from its implementation.
- Composite: A tree structure of simple and composite objects.
- Decorator: Add responsibilities to objects dynamically.
- Façade: A single class that represents an entire subsystem.
- Flyweight: A fine-grained instance used for efficient sharing.
- Proxy: An object representing another object.

> Note: To remember structural patterns, use (ABCDFPP)

### Behavioral Patterns

- Mediator: Defines simplified communication between classes.
- Memento: Capture and restore an object's internal state.
- Interpreter: A way to include language elements in a program.
- Iterator: Sequentially access the elements of a collection.
- Chain of Resp: A way of passing a request between a chain of objects.
- Command: Encapsulate a command request as an object.
- State: Alter an object's behavior when its state changes.
- Strategy: Encapsulates an algorithm inside a class.
- Observer: A way of notifying change to a number of classes.
- Template Method: Defer the exact steps of an algorithm to a subclass.
- Visitor: Defines a new operation to a class without change.

Note: Just remember Music...... 2 MICS On TV ' (MMICCSOTVI).

Note: No source code is provided for the architecture section, as much of the content can be clear from good UML diagrams.

### (A) What is the difference between Factory and Abstract Factory Patterns?

Note: This is quite a confusing architecture question, especially in the design pattern section. The interviewer can take you for a nice ride. So get the difference in your heart.

First read the definition provided in the first question about both these patterns. The common thing they have is that they belong to creational patterns. In short, they hide the complexity of creating objects.

The main difference between Factory and Abstract Factory is that the Factory Method uses inheritance to decide which object has to be instantiated, while Abstract Factory uses delegation to decide the instantiation of an object. We can say Abstract Factory uses the Factory Method to complete the architecture. Abstract Factory is one level higher in abstraction over Factory.

The two class diagrams below will provide an overview of the actual difference. The first figure shows a sample implementation of the Factory Pattern. In this figure, there are two basic sections:

- The actual product section, i.e., Class “Product,” which inherits from an abstract class “AbstractProduct”.
- The creational aspect section, i.e., “ConcreteCreator” class, which inherits from class “Creator”.

Now there are some rules the client will have to follow who will need the “Product” object. He will never refer directly to the actual “Product” object; he will refer to the “Product” object using “AbstractProduct”.
