# Designing Secure Android Applications

Many Android applications integrate with core applications such as the Phone, Camera, Location-Based Services, and Contacts. Make sure you take all the precautions necessary to secure and protect private user data such as names, locations, and contact information used by your application. This includes safeguarding personal user data on application servers and during network transmission.

![](bbox=[0.02, 0.26, 0.05, 0.32])

Tip If your application accesses, uses, or transmits private data, especially usernames, passwords, or contact information, it's a good idea to include an End User License Agreement (EULA) and a privacy policy with your application. Also keep in mind that privacy laws vary by country.

# Handling Private Data

To begin with, limit the private or sensitive data your application stores as much as possible. Don't store this information in plain text, and don't transmit it over the network without safeguards. Do not try to work around any security mechanisms imposed by the Android framework. Store private user data in private application files, which are private to the application, and not in shared parts of the operating system. Do not expose application data in content providers without enforcing appropriate permissions on other applications. Use the encryption classes available in the Android framework when necessary. Consider using SQLCipher, an encrypted version of SQLite, where appropriate. SQLCipher is not built into Android, but you may download and configure this for inclusion in your application. To learn more about SQLCipher, see https://guardianproject.info/code/sqlcipher.

# Transmitting Private Data

The same cautions about handling private data should apply to any remote network data storage (such as application servers or cloud storage) and network transmission. Make sure any servers or services that your application relies on are properly secured against identity or data theft and invasion of privacy. Treat any servers your application uses like any other part of the application: test these areas thoroughly. Any private data transmitted should be secured using typical security mechanisms such as SSL. The same rules apply when enabling your application for backups using services such as Android Backup Service or Auto Backup for Apps.

# Designing Android Applications for Maximum Profit

For billing and revenue generation, Android applications generally fall into one or more of the following categories:

+   - Free applications (including those with advertising revenue)

+   - Single payment (pay once)