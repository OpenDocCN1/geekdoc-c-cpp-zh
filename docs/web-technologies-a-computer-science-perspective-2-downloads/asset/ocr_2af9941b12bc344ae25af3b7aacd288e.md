# TABLE 8.2 Some Elements of Web Application Deployment Descriptors

| Element | Use (as Child of web-app) |
| :--- | :--- |
| display-name | Provides name to be displayed for application (for example, in Manager's Display Name field). |
| description | Provides text describing the web application for documentation purposes. |
| context-param | Provides parameter value that can be used by components for initialization. |
| servlet | Associates a name with either a servlet class or a JSP document and optionally sets other options and parameters for the servlet or JSP document. |
| servlet-mapping | Associates a URL (or a set of URLs) with one of the servlet names defined by a servlet element. |
| session-config | Specifies the default for the length of time that a session can be idle before being terminated. |
| mime-mapping | Associates file extensions with MIME types. |
| welcome-file-list | Specifies a list of files. If an HTTP request is mapped to a directory within this application, the server will search within the directory for one of these files and respond with the first file found. If no file is found, the directory contents are displayed by default. |
| error-page | Specifies a response (static web page or application component) that will provide the HTTP response when either a specified HTTP error status code is generated or a specified Java exception is thrown to the container. |
| jsp-config | Associates certain information with the JSP documents of an application, such as the location of tag library files and settings for certain JSP options. |
| security-role | Defines a "role" (e.g., manager, customer) to be used for purposes of allowing or denying access to certain resources of a web application. |
| security-constraint | Specifies application resources that should be access-protected and indicates which user roles will be granted access to these resources. |
| login-config | Specifies how the container should request user-name and password information (which will subsequently be mapped to one or more roles) when a user attempts to access a protected resource. |

An example deployment descriptor for the HelloCounter application is given in Figure 8.6. In order to associate this descriptor with the web application, the document should be given the name web.xml and placed in a directory named WEB-INF that is a subdirectory of the HelloCounter directory we created earlier. The WEB-INF directory is treated in a special way by the web server: any attempt to access this directory or its contents will receive an HTTP status code of 404 (resource not available) in the response. In addition to the deployment descriptor, other resources that should not be accessed directly by end users are normally placed within WEB-INF. For example, the normal location for servlet and other Java class files is in the classes subdirectory of web-INF. Such classes are automatically loaded as part of the web application.

A deployment descriptor compliant with the Java Servlet 2.4 specification must include the default namespace declaration shown in the web-app start tag and must also specify 2.4 as the value of the required version attribute. While not required, it is also