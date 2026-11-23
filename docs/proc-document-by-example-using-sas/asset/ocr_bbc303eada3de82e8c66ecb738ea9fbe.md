things:

+   - Always use the CATALOG= option to make sure graphs are copied to a permanent catalog.
+   - Use one of the DEVICE types listed below in the GOPTIONS statement. This will store the graphics in a tabular format within the document, which does not require the presence of a graphics catalog to replay. These are the exceptions referred to in the introduction to this section.

```
goptions device=java|javaimg|activex|actximg
```