To verify that the signature was really from Alice, Bob checks the signature by using the public key from Alice. The hte array containing the public key blob can be imported to a CngKey object with the static Import method. The ECngCngClass is then used to verify the signature by invoking VerifyData:

```
static bool VerifySignature(byte[] data, byte[] signature, byte[] publicKey)
{
    bool retValue = false;

    using (CngKey key = CngKey.Import(publicKey,
        CngKeyBlobFormat.GenericPublicBlob))
    using (var signingAlg = new ECDsaCng(key))
    {
        retValue = signingAlg.VerifyData(data, signature);
        signingAlg.Clear();
    }

    return retValue;
}
```

# Key Exchange and Secure Transfer

This section uses a more-complex example to demonstrate exchanging a symmetric key for a secure transfer by using the EC Diffie-Hellman algorithm. The Main method contains the primary functionality. Alice creates an encrypted message and sends it to Bob. Before the message is created and sent, key pairs are created for Alice and Bob. Bob has access only to Alice’s public key, and Alice has access only to Bob’s public key (code file SecureTransfer/Program.cs):

```
using System;
using System.IO;
using System.Security.Cryptography;
using System.Text;
using System.Threading.Tasks;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static CngKey aliceKey;
        static CngKey bobKey;
        static byte[] alicePubKeyBlob;
        static byte[] bobPubKeyBlob;

        static void Main()
        {
            Run();
            Console.ReadLine();
        }

        private async static void Run()
        {
            try
            {
                CreateKeys();
                byte[] encryptedData = await AliceSendsData("secret message");
                await BobReceivesData(encryptedData);
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
        }
```