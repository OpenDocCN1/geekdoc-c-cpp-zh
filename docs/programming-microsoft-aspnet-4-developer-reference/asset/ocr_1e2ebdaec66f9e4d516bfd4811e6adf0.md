A good way to poll a local or remote resource is through a timer callback. Let's break the procedure into a few steps:

+   1. The custom XmlDataCacheDependency class gets ready for the overall functionality. It initializes some internal properties and caches the polling rate, file name, and XPath expression to find the subtree to monitor.

+   2. After initialization, the dependency object sets up a timer callback to access the file periodically and check contents.

+   3. In the callback, the return value of the XPath expression is compared to the previously stored value. If the two values differ, the linked cache item is promptly invalidated.

There's no need for the developer to specify details about how the cache dependency is broken or set up. The CacheDependency class takes care of it entirely.

![](bbox=[0.08, 0.35, 0.13, 0.4])

> Note If you're curious to know how the Cache detects when a dependency is broken, read on. When an item bound to a custom dependency object is added to the Cache, an additional entry is created and linked to the initial item. NotifyDependencyChanged simply invalidates this additional element which, in turn, invalidates the original cache item.

# Implementing the Dependency

The following source code shows the core implementation of the custom XmlDataCacheDependency class:

```
public class XmlDataCacheDependency : CacheDependency
{
    // Internal members
    static Timer _timer;
    Int32 _pollSecs = 10;
    String _fileName;
    String _xpathExpression;
    String _currentValue;

    public XmlDataCacheDependency(String file, String xpath, Int32 pollTime)
    {
        // Set internal members
        _fileName = file;
        _xpathExpression = xpath;
        _pollSecs = pollTime;

        // Get the current value
        _currentValue = CheckFile();
    }
```