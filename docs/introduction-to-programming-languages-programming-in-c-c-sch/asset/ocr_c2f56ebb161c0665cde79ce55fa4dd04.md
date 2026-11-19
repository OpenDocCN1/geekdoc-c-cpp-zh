```
try{lblEncrypted.Text = myClient.Encrypt(txtInput.Text);}
catch (Exception ec){lblEncrypted.Text = ec.Message.ToString();}
try{lblDecrypted.Text = myClient.Decrypt(lblEncrypted.Text);}
catch (Exception dc){lblDecrypted.Text = dc.Message.ToString();}
}
}
```

# Step 6. Test the ASP.Net Client

To build the page and start the page, the test window will be opened in a web browser, as shown in Figure 6.20. Enter a string and click the “Submit” button. The encrypted string should be displayed.

![](bbox=[0.16, 0.27, 0.82, 0.47])

Figure 6.20. Accessing WCF service using ASP.Net website.

Now, you can extend the application to include the decryption of the encrypted text. To test your decryption service, you can copy and paste the encrypted string into the decryption textbox and see if the decrypted text is the same as the text before the encryption.

# 6.6 Silverlight and Phone Applications Development

ASP.Net Applications discussed in the previous section allows us to develop web applications with convenient graphic users interface. Silverlight further enables us to develop graphic users interface with animation. Silverlight can be used to develop both web applications and phone applications.

As smartphones also support ordinary web browsers, any website application can be executed on smartphones. However, the phone apps are different from web apps in several aspects. The phones have a smaller screen, and screen orientation can change when the phone is rotated. The phones have their sensory devices such as vibration sensor, GPS sensor, camera, and touch screen. The apps development can take advantage of the sensors. The phones have limited computing and storage capacity, but can be backed up by backend servers.

# 6.6.1 Silverlight Applications

Silverlight is a general website application development platform, which is a compact version of the Windows Presentation Foundation (WPF). Silverlight extends ASP.Net’s GUI capacity for developing better presentation layer; particularly it adds the animation functions for developing applications that are more dynamical. Figure 6.21 gives an overview of the development packages on Visual Studio environment.