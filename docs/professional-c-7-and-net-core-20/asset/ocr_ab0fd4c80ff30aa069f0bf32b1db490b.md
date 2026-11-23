# Namespaces

+   - System
+   - System.IO
+   - System.Security.Cryptography
+   - System.Text
+   - System.Threading.Tasks

The Main method contains the primary functionality. Alice creates an encrypted message and sends it to Bob. Before the message is created and sent, key pairs are created for Alice and Bob. Bob has access only to Alice’s public key, and Alice has access only to Bob’s public key (code file SecureTransfer/Program.cs):

```
private CngKey _aliceKey;
private CngKey _bobKey;
private byte[] _alicePubKeyBlob;
private byte[] _bobPubKeyBlob;

static async Task Main()
{
    var p = new Program();
    await p.RunAsync();
    Console.ReadLine();
}

public async Task RunAsync()
{
    try
    {
        CreateKeys();

        Byte[] encryptedData =
            await AliceSendsDataAsync("This is a secret message for Bob*");
        await BobReceivesDataAsync(encryptedData);
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

In the implementation of the CreateKeys method, keys are created to be used with the EC Diffie-Hellman 521 algorithm:

```
public void CreateKeys()
{
    aliceKey = CngKey.Create(CngAlgorithm.ECDiffieHellmanP521);
    bobKey = CngKey.Create(CngAlgorithm.ECDiffieHellmanP521);
    alicePubKeyBlob = aliceKey.Export(CngKeyBlobFormat.EccPublicBlob);
    bobPubKeyBlob = bobKey.Export(CngKeyBlobFormat.EccPublicBlob);
}
```

In the method AliceSendsDataAsync, the string that contains text characters is converted to a byte array by using the Encoding.Async. An ECDiffieHellmanCng object is created and initialized with the key pair from Alice. Alice creates a symmetric key by using her key pair and the public key from Bob, calling the method DeriveKeyMaterial. The returned symmetric key is used with the symmetric algorithm AES to encrypt the data. AesCryptoServiceProvider requires the key and an initialization vector (IV). The IV is generated automatically from the random number generator. From a security viewpoint, it is OK to use the EC Diffie-Hellman algorithm, but the IV must also be exchanged. From a security standpoint, it is OK to transfer the IV unencrypted across the network—only the key exchange must be secured. The IV is stored