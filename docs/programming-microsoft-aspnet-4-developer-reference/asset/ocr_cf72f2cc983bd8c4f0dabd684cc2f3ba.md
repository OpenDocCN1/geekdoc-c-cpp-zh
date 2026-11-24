| Property | Description |
|---|---|
| Files | Gets a collection of client-uploaded files. The property requires the HTTP Content-Type header to be set to multipart/form-data. |
| Filter | Gets or sets a Stream-based object through which all HTTP input passes when received. The filtered input is anything read via InputStream. |
| Form | Gets a name-value collection filled with the values of the input fields in the form posted. The collection is populated when the Content-Type header is either application/x-www-form-urlencoded or multipart/form-data. |
| Headers | Gets a name-value collection filled with all the header values in the request. |
| InputStream | Gets a Stream object representing the contents of the incoming HTTP content body. |
| Params | Gets a name-value collection that is a union of four other similar collections: QueryString, Form, ServerVariables, and Cookies. |
| QueryString | Gets a name-value collection containing all the query string variables sent by the client. |
| ServerVariables | Gets a name-value collection filled with a collection of Web server-defined variables. |
| UserHostAddress | Gets the Internet Protocol (IP) address of the remote client. |
| UserHostName | Gets the Domain Name System (DNS) name of the remote client. |
| UserLanguages | Gets an array of strings denoting the list of the languages accepted by the client for the specified request. The languages are read from the Accept-Language header. |

The Params collection combines four different but homogeneous collections—QueryString, Form, ServerVariables, and Cookies—it replicates the information contained in each of them. The collections are added in the following order: QueryString, Form, Cookies, and finally ServerVariables.

# Information About the Connection

Table 16-14 lists the properties that relate to the open connection.

**TABLE 16-14 Properties Describing the Connection**

| Property | Description |
|---|---|
| ApplicationPath | Gets the virtual path of the current application. |
| IsAuthenticated | Indicates whether or not the user has been authenticated. |
| IsLocal | Indicates if it is a local request. |
| IsSecureConnection | Indicates whether the connection is taking place over a Secure Sockets Layer (SSL) using HTTPS. |
| LogonUserIdentity | Gets an object representing the Windows identity of the current user as logged on at the IIS gate. |
| Path | Gets the virtual path of the current request. |
| PathInfo | Gets additional path information for the requested resource, if any. The property returns any text that follows the URL. |
| PhysicalApplicationPath | Gets the file system path of the current application's root directory. |