(PersistKeysToRegistry), and you can create your own method to persist the key to a custom store. The lifetime of the created keys is defined by the method SetDefaultKeyLifetime. Next, the keys are protected by calling ProtectKeysWithDpapi. This method protects the keys using the DPAPI, which encrypts the stored keys with the current user. ProtectKeysWithCertificate allows using a certificate for key protection. The API also defines the method UseEphemeralDataProtectionProvider in which keys are stored just in memory. When the application is started again, new keys need to be generated. This is a great feature for unit testing (code file DataProtectionSample/Program.cs):

```
public static MySafe SetupDataProtection()
{
    var serviceCollection = new ServiceCollection();
    serviceCollection.AddDataProtection()
    .PersistKeysToFileSystem(new DirectoryInfo(@"."))
    .SetDefaultKeyLifetime(TimeSpan.FromDays(20))
    .ProtectKeysWithDpapi();

    IServiceProvider services = serviceCollection.BuildServiceProvider();

    return ActivatorUtilities.CreateInstance<MySafe>(services);
}
```

> NOTE Dependency injection is explained in detail in Chapter 20, “Dependency Injection.”

Now the heart of the data protection application is implemented, and the Write and Read methods can take advantage of MySafe to encrypt and decrypt the user’s content:

```
public static void Write(MySafe safe, string fileName)
{
    Console.WriteLine("enter content to write:");
    string content = Console.ReadLine();
    string encrypted = safe.Encrypt(content);
    File.WriteAllText(fileName, encrypted);
    Console.WriteLine($"content written to {fileName}");
}
```

```
public static void Read(MySafe safe, string fileName)
{
    string encrypted = File.ReadAllText(fileName);
    string decrypted = safe.Decrypt(encrypted);
    Console.WriteLine(decrypted);
}
```

# User Secrets

Having the connection string in the configuration file is not a big problem as long as Windows authentication is used. When you store username and password with the connection string, it can be a big issue to add the connection string to a configuration file and store the configuration file along with the source code repository. Having a public repository and storing Amazon or Azure keys with the configuration can lead to losing thousands of dollars very quickly. Hackers’ background jobs comb through public GitHub repositories to find Amazon keys to hijack accounts and create virtual machines for making Bitcoins. Visit https:// www.humankode.com/security/how-a-bug-in-visual-studio-2015-exposed-my-source-code-on- github-and-cost-me-6500-in-a-few-hours to find out more about the situation.

.NET Core has some mitigations around this: user secrets. With user secrets, configuration is not stored in a configuration file of the project; it is stored in a configuration file associated with your account.