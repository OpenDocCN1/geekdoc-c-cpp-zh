**MORE INFO SYS.CERTIFICATES**
You can learn more about the sys.certificates catalog view at http://technet.microsoft.com/en-us/library/ms189774(SQL.110).aspx.

# # Troubleshooting Endpoints

The first step in troubleshooting endpoints is to understand the precise configuration of the endpoint that is causing the issue you must resolve. You can query the following catalog views to determine more about the configuration of endpoints configured on a Database Engine instance:

+   - **sys.database_mirroring_endpoints** Provides information on endpoints used for database mirroring and AlwaysOn Availability Groups. You can use this catalog view to determine the connection authentication type and the properties of any certificate used to secure the endpoint.

+   - **sys.endpoints** Provides information about each endpoint created on the instance. Includes information on endpoint protocol, payload type, and endpoint state.

+   - **sys.http_endpoints** Provides information on each endpoint that uses the HTTP protocol. Enables you to determine whether Secure Sockets Layer (SSL) is in use and the type of authentication method that has been configured for the endpoint.

+   - **sys.service_broker_endpoints** Provides information on service broker endpoints, including authentication configuration, encryption algorithm, and the identifier of any certificate used for authentication.

+   - **sys.tcp_endpoints** Provides information about the TCP endpoints in the system, including port number, IP address, and whether the port is dynamic.

**MORE INFO ENDPOINT CATALOG VIEWS**
You can learn more about endpoint catalog views at http://msdn.microsoft.com/en-us/library/ms180076.aspx.

When troubleshooting the security endpoint, you might need to alter the authentication or encryption settings. It is also possible that the endpoint is in a stopped state. You can configure an existing endpoint by using the ALTER ENDPOINT Transact-SQL statement. For example:

+   - To start a stopped endpoint, use the ALTER ENDPOINT statement with the STATE parameter.

+   - You can change the endpoint authentication by using the ALTER ENDPOINT statement with the AUTHENTICATION parameter.

+   - You can enable, disable, or require encryption by using the ALTER ENDPOINT statement with the ENCRYPTION parameter.