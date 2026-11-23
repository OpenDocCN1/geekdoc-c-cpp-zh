

可以通过设置 TraceSource 的 Switch 属性以编程方式关联跟踪开关。在以下示例中，关联的开关类型为 SourceSwitch，名称为 Wrox.ProCSharp.Diagnostics，级别为 Verbose：

```
internal static SourceSwitch traceSwitch =
    new SourceSwitch("Wrox.ProCSharp.Diagnostics")
    { Level = SourceLevels.Verbose };
internal static TraceSource trace =
    new TraceSource("Wrox.ProCSharp.Diagnostics")
    { Switch = traceSwitch };
```

将级别设置为 Verbose 表示应写入所有跟踪消息。如果将值设置为 Error，则仅显示错误消息。将值设置为 Information 表示将显示错误、警告和信息消息。通过再次写入跟踪消息，您可以在运行调试器时在“输出”窗口中看到这些消息。

通常，您希望通过更改配置而不是重新编译应用程序来更改开关级别。跟踪源可以在应用程序配置文件中配置。跟踪在 <system.diagnostics> 元素内配置。跟踪源作为 <sources> 的子元素，使用 <source> 元素定义。配置文件中的源名称必须与程序代码中的源名称完全匹配。在下一个示例中，跟踪源具有与名称 MySourceSwitch 关联的 System.Diagnostics.SourceSwitch 类型的开关。开关本身在 <switches> 节内定义，开关级别设置为 verbose（配置文件 TracingDemo/App.config）：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <system.diagnostics>
        <sources>
            <source name="Wrox.ProCSharp.Diagnostics" switchName="MySourceSwitch"
                switchType="System.Diagnostics.SourceSwitch" />
            <switches>
                <add name="MySourceSwitch" value="Verbose"/>
            </switches>
        </sources>
    </system.diagnostics>
</configuration>
```

现在，您只需更改配置文件即可更改跟踪级别；无需重新编译代码。更改配置文件后，必须重新启动应用程序。

## 跟踪侦听器

默认情况下，跟踪信息写入 Visual Studio 调试器的“输出”窗口；但通过更改应用程序配置，您可以将跟踪输出重定向到不同位置。

跟踪结果应写入的位置由跟踪侦听器定义。跟踪侦听器派生自抽象类 TraceListener。.NET 包含多个跟踪侦听器，用于将跟踪事件写入不同目标。对于基于文件的跟踪侦听器，基类 TextWriterTraceListener 用于写入 XML 文件，DelimitedListTraceListener 用于写入分隔文件。写入事件日志使用 EventLogTraceListener 或 EventSchemaTraceListener 类。如果您还想将跟踪事件写入 Windows Vista。您也可以使用 System.Web.Diagnostics 跟踪将跟踪写入 Web 跟踪，并使用 WebPageTraceListener 将 System.Diagnostics 跟踪写入 Web 跟踪文件 trace.axd。

.NET Framework 提供了许多可写入跟踪信息的侦听器；但如果提供的侦听器无法满足您的要求，您可以通过从基类 TraceListener 派生类来创建自定义侦听器。使用自定义侦听器，您可以，例如，将跟踪信息写入 Web 服务，将消息写入您的移动电话等。然而，在手机上接收数百条消息通常并不可取，并且使用详细跟踪时，这可能会变得非常昂贵。

您可以通过创建侦听器对象并将其分配给 TraceSource 类的 Listeners 属性，以编程方式配置跟踪侦听器。但是，通常更有趣的是只需更改配置来定义不同的侦听器。

您可以将侦听器配置为 `<source>` 元素的子元素。使用侦听器时，您定义侦听器类的类型，并使用 initializeData 指定侦听器输出应发送到的位置。以下配置定义了 XmlWriterTraceListener 以写入文件 demotrace.xml，以及 DelimitedListTraceListener 以写入文件 demotrace.txt（配置文件 TracingDemo/App.config）：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <system.diagnostics>
    <sources>
      <source name="Wrox.ProCSharp.Diagnostics" switchName="MySourceSwitch"
        switchType="System.Diagnostics.SourceSwitch">
        <listeners>
          <add name="XmlListener"
            type="System.Diagnostics.XmlWriterTraceListener"
            traceOutputOptions="None"
            initializeData="c:/log/mytrace.xml" />
          <add name="System.Diagnostics.DelimitedListTraceListener"
            type="System.Diagnostics.DelimitedListTraceListener"
            traceOutputOptions="DateTime, ProcessId"
            initializeData="c:/log/mytrace.txt" />
        </listeners>
      </source>
    </sources>
    <switches>
      <add name="MySourceSwitch" value="Verbose"/>
    </switches>
  </system.diagnostics>
</configuration>
```

使用侦听器，您还可以指定应将哪些其他信息写入跟踪日志。此信息使用 traceOutputOptions XML 特性指定，并由 TraceOptions 枚举定义。该枚举定义了 Callstack、DateTime、LogicalOperationStack、ProcessId、ThreadId 和 None。您可以将此逗号分隔的信息添加到 traceOutputOptions XML 特性中，如带分隔符的跟踪侦听器所示。

以下是 DelimitedListTraceListener 的分隔文件输出，包括进程 ID 和日期/时间：

```
"Wrox.ProCSharp.Diagnostics":Start:0:"Main started":7724:"":
"2012-05-01T14:31:50.8677212Z":
"Wrox.ProCSharp.Diagnostics:Information:0:"Info message":7724:"Main":
"2012-05-01T14:31:50.8797322Z":
"Wrox.ProCSharp.Diagnostics:Error:3:"Error message":7724:"Main":
"2012-05-01T14:31:50.8817119Z":
"Wrox.ProCSharp.Diagnostics:Information:2:"detail","4","5":7724:"Main":
"2012-05-01T14:31:50.8817119Z":
```

XmlWriterTraceListener 的 XML 输出始终包含计算机名称、进程 ID、线程 ID、消息、创建时间、源和活动 ID。其他字段（如调用堆栈、逻辑操作堆栈和时间戳）会根据跟踪输出选项而有所不同。

> **注意** 您可以使用 XmlDocument、XPathNavigator 和 XElement 类来分析 XML 文件的内容。这些类在第 34 章“操作 XML”中介绍。

如果侦听器应由多个跟踪源使用，您可以将侦听器添加到与跟踪源独立的 <sharedListeners> 元素中。使用共享侦听器配置的侦听器名称必须从跟踪源的侦听器中引用：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.diagnostics>
<sources>
<source name="Wrox.ProCSharp.Diagnostics" switchName="MySourceSwitch"
switchType="System.Diagnostics.SourceSwitch">
<listeners>
<add name="myListener"
type="System.Diagnostics.XmlWriterTraceListener"
traceOutputOptions="None">
<initializeData="C:/Logs/mytrace.xml" />
</add>
</listeners>
</source>
</sources>
<sharedListeners>
<add name="delimitedListener" delimiter=","
type="System.Diagnostics.DelimitedListTraceListener"
traceOutputOptions="DateTime, ProcessId"
initializeData="C:/Logs/mytrace.txt" />
</sharedListeners>
<switches>
<add name="MySourceSwitch" value="Verbose"/>
</switches>
</system.diagnostics>
</configuration>
```

## 筛选器

每个侦听器都有一个 Filter 属性，用于定义侦听器是否应写入跟踪消息。例如，可以将多个侦听器与同一跟踪源一起使用。一个侦听器将详细消息写入日志文件，另一个侦听器将错误消息写入事件日志。在侦听器写入跟踪消息之前，它会调用关联筛选器对象的 ShouldTrace 方法，以确定是否应写入跟踪消息。

筛选器是派生自抽象基类 TraceFilter 的类。.NET 提供两个筛选器实现：SourceFilter 和 EventTypeFilter。使用源筛选器，您可以指定仅从特定源写入消息。事件类型筛选器是开关功能的扩展。使用开关，可以根据跟踪严重级别定义事件源是否应将跟踪消息转发到侦听器。如果跟踪消息被转发，则侦听器可以使用筛选器来确定是否应写入消息。

更改后的配置现在定义，由于定义了 EventTypeFilter，分隔侦听器仅在严重级别为警告或更高时才会写入跟踪消息。XML 侦听器指定 SourceFilter，仅接受来自源 Wrox.ProCSharp.Diagnostics 的跟踪消息。如果有大量源定义为将跟踪消息写入同一侦听器，您可以更改侦听器的配置，以专注于来自特定源的跟踪消息。

