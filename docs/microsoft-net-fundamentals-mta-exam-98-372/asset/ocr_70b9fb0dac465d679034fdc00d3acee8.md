```
{
    decryptedText = sr.ReadToEnd();
}
}
}
return decryptedText;
}
```

+   4. Set the project as the startup project.

+   5. Build and run the program (press Ctrl+F5), and then review the output in the console window.

In this exercise, you first create an instance of the AesManaged class. The secret key and the IV are specified by using the Key and the IV properties, respectively. You can provide your own key and IV, or else you can use the key and IV randomly generated for you by the AesManaged class, as in the exercise. The program then encrypts the given data as part of the AesEncrypt method and then decrypts the encrypted data as part of the AesDecrypt method.

The AesEncryptor method uses the AesManaged.CreateEncryptor to create an encryptor using the secret key and initial vector values, which is used by the CryptoStream object to write the encrypted data.

The AesDecrypt method works in the opposite direction; it uses the AesManaged.CreateDecryptor to create a decryptor using the same shared secret key and initial vector values, which is used by the CryptoStream object to read the decrypted data.

# Using Public-Key Encryption

> Public-key encryption protects data by using a set of two cryptographically paired keys. One key is called a private key, and it is known only to its owner. The second key is called a public key, which belongs to the owner, but as the name suggests, it can be made public to anyone.

The public key and the private key are cryptographically paired. That is, the data encrypted using a public key can only be decrypted using the corresponding private key. Additionally, the data signed by a private key can be verified only by the corresponding public key.

Let's say Bob wants to transfer an encrypted message to Alice. Bob and Alice can use the public key encryption as follows:

+   • Alice generates a private/public key pair. She keeps the private key secret and sends her public key to Bob in an email.

+   • Bob takes Alice's public key and encrypts the message using it. Bob then sends the encrypted message to Alice.

+   • Alice receives the encrypted message and uses her private key to decrypt the message.

If Alice were to transfer an encrypted message to Bob, the entire process would be done in reverse. She would then use Bob's public key for encryption and Bob would use his private key to decrypt that message. When a sender and receiver communicate encrypted data by using the public key cryptography, they don't need to share the private-key information. Only the public key is shared.

Because the private key is known only to the owner of the key, it can be used for providing digital signatures. Sending an authenticated message between Alice and Bob will work as follows:

+   • Alice signs the message using her private key and sends the message to Bob along with her public key.