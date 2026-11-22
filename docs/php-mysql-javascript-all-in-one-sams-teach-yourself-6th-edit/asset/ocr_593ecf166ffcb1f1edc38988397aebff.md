![](bbox=[0.085, 0.13, 0.665, 0.37])

**FIGURE C.3** The Apache24 folder after it has been moved to the root of the C drive.

In the next section, you learn about the Apache configuration file and eventually start up your new server.

# # Apache Configuration File Structure

Apache keeps all its configuration information in text files. The main file is `httpd.conf`. This file contains directives and containers that enable you to customize your Apache installation. Directives contain specific settings of Apache, such as authorization, performance, and network parameters. Containers specify the context to which those settings refer. For example, authorization configuration can refer to the server as a whole, to a directory, or to a single file.

# ## Directives

The following rules apply for Apache directive syntax:

+   - The directive arguments follow the directive name.
+   - The directive arguments are separated by spaces.
+   - The number and type of arguments vary from directive to directive; some have no arguments.
+   - A directive occupies a single line, but you can continue it on a different line by ending the previous line with a backslash character ( \\ ).

The Apache server documentation offers a quick reference for directives at http://httpd.apache.org/docs/2.4/mod/quickref.html. You’ll soon learn about some of the basic directives, but you should supplement your knowledge using the online documentation.