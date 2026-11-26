# Chapter 2: The Ten-Minute Guide to Using CAS from Python

+   - Importing SWAT and Getting Connected
+   - Running CAS Actions
+   - Loading Data
+   - Executing Actions on CAS Tables
+   - Data Visualization
+   - Closing the Connection
+   - Conclusion

If you are already familiar with Python, have a running CAS server, and just can't wait to get started, we've written this chapter just for you. This chapter is a very quick summary of what you can do with CAS from Python. We don't provide a lot of explanation of the examples; that comes in the later chapters. This chapter is here for those who want to dive in and work through the details in the rest of the book as needed.

In all of the sample code in this chapter, we are using the IPython interface to Python.

# Importing SWAT and Getting Connected

The only thing you need to know about the CAS server in order to get connected is the host name, the port number, your user name, and your password. The SWAT package contains the CAS class that is used to communicate with the server. The arguments to the CAS class are hostname, port, username, and password1, in that order. Note that you can use the REST interface by specifying the HTTP port that is used by the CAS server. The CAS class can autodetect the port type for the standard CAS port and HTTP. However, if you use HTTPS, you must specify protocol = 'https' as a keyword argument to the CAS constructor. You can also specify 'cas' or 'http' to explicitly override autodetection.