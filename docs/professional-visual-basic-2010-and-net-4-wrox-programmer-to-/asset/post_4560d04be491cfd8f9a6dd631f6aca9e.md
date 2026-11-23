
```vb
Dim pwd As String = Password.Get(context)

Dim inBuffer As Byte()
Dim outBuffer As Byte()

'the key is the input to the encryptor
'we can only decrypt using the same password
aes.Key = hash.ComputeHash(System.Text.Encoding.ASCII.GetBytes(pwd))
'Electronic Codebook format (each block is encrypted individually)
aes.Mode = CipherMode.ECB

Dim encryptor As ICryptoTransform = aes.CreateEncryptor()
inBuffer = Encoding.ASCII.GetBytes(plaintext)

'here's the actual encryption
outBuffer = encryptor.TransformFinalBlock(inBuffer,
    0, inBuffer.Length)

'store the output in the current workflow context
'Base64 to avoid any high ASCII issues
Output.Set(context, Convert.ToBase64String(outBuffer))
End Sub
End Class
```

### Code snippet from CustomActivity

The encryption uses the AES encryption, although you could use any of the encryption methods in the System.Security.Cryptography namespace. You can see Chapter 34 for more details on the classes in this namespace, but the mechanics of using them are as follows:

- 1. Create an instance of one of the cryptography service providers.
- 2. Set the Key (and optionally IV, or initialization vector, properties) on the service provider. This is the value used to provide the encryption (i.e., the password).
- 3. Create an actual encryptor using the service provider.
- 4. Encrypt the text. Note that the encryption method (TransformFinalBlock) does not take a string, but an array of bytes, so you need to convert your input (and output).

Add another class (DecryptActivity) to the project. The code for the DecryptActivity is basically a mirror image of the EncryptActivity:

```vb
Imports System.Activities
Imports System.Security
Imports System.Security.Cryptography
Imports System.Text

Public Class DecryptActivity
    Inherits CodeActivity

    Public Property Input As InArgument(Of String)
    Public Property Password As InArgument(Of String)
    Public Property Output As OutArgument(Of String)

    Protected Overrides Sub Execute(ByVal context As CodeActivityContext)
        Dim aes As New AesCryptoServiceProvider
        Dim hash As New MD5CryptoServiceProvider

        'convert the input parameters from the current context
        Dim encryptedtext As String = Input.Get(context)
        Dim pwd As String = Password.Get(context)

        Dim inBuffer As Byte()
        Dim outBuffer As Byte()

        'generate security hash from the password
        aes.Key = hash.ComputeHash(Encoding.ASCII.GetBytes(pwd))
        aes.Mode = CipherMode.CBC

        'create decryptor
        Dim decryptor As ICryptoTransform = aes.CreateDecryptor()
        Dim inBuffer = Convert.FromBase64String(encryptedText)

        'do actual decryption
        outBuffer = decryptor.TransformFinalBlock(inBuffer, 0, inBuffer.Length)

        'Save the decrypted text to the current workflow context
        Output.Set(context, Encoding.ASCII.GetString(outBuffer))

    End Sub

End Class
```

The main difference between the two activities is that rather than create an encryptor, you create a decryptor. In addition, because the output of the encryptor was converted to a base 64 string, it is converted to a byte array using FromBase64String.

![](img/855329d412afe94041d9d66af91073f1_941_0.png)

New activities will not appear in the Toolbox until they have been compiled, so build the project to ensure that everything is working. Once you have done that, you can build your workflow to test the two activities. Switch to the workflow designer. You should see the new activities in the Toolbox (see Figure 26-18).

Drag a Sequence activity onto the designer, and then add an EncryptActivity, DecryptActivity, and WriteLine activity to it. The final workflow should look like Figure 26-19.

![](img/855329d412afe94041d9d66af91073f1_941_1.png)

The input parameters will be provided by the host console application. To do this, you need to configure the workflow with the desired parameters. You then provide them to the workflow by including a Dictionary containing those parameters. Click the Arguments link on the workflow designer. You will use two input parameters (for the text to encrypt and the password) and an output parameter (for the decrypted text). The names of these parameters do not need to match the properties of the custom activities, but the case is significant in the Dictionary, so you need to ensure that they are added correctly (see Figure 26-20).

| Name | Direction | Argument type | Default value |
|---|---|---|---|
| inputText | In | String | Color a 10 expression |
| inputPassword | In | String | Enter a 10 expression |
| outputText | Out | String | Default value not supported |
| Create Argument | | | |

FIGURE 26-20

Similarly, you need a variable to hold the temporary value after the encryption, so add a new variable using the Variables pane of the designer. The name is not important, but it should be a String. In the table below, this variable is called tempText.

Now you're ready to set the properties for the activities. The following table shows how they should be set:

| ACTIVITY | PROPERTY | VALUE |
| :--- | :--- | :--- |
| EncryptActivity | Input | inputText |
| | Password | password |
| | Output | tempText |
| DecryptActivity | Input | tempText |
| | Password | password |
| | Output | outputText |
| WriteLine | Text | String |
| | | String.Format("*{0} encrypted is {1} and decrypted is {2}", inputText, tempText, outputText) |

You can now turn your attention to the main routine that will call the workflow. The input to the workflow and the output of the Invoke method are both of type Dictionary(Of String, Object). The key you use to add the item to the Dictionary is important, as it should match the names of the arguments you added to the workflow, including the case of name. The following code shows the Main method of the console application:

```vb
Shared Sub Main()
    Dim params As New Dictionary(Of String, Object)
    Dim output As New Dictionary(Of String, Object)

    'add the input parameters
    params.Add("inputText", "Some text to encrypt")
    params.Add("password", "Supr35cr3t!")

    Console.WriteLine("The original text is: {0}",
    params.Item("inputText").ToString())

    output = WorkflowInvoker.Invoke(params)
    Console.WriteLine("The decrypted string is: {0}",
    output.Item("outputText").ToString())

    Console.WriteLine("Press ENTER to exit")
    Console.ReadLine()
End Sub
```

You could reuse the Dictionary for both input and output, but in this case two dictionaries are created to avoid any confusion. The two input parameters are added to the input dictionary, keeping in mind that case is significant and should match the arguments you created earlier on the workflow. This input dictionary is added as a parameter in the call to the workflowInvoker.Invoke. This also populates the output dictionary with any output arguments of the workflow -- in this case, the outputText. Running this workflow should display the same text for input and output.

## Dynamically Loading Workflows

As each workflow is a self-contained block of XAML, you might want to dynamically load your workflows, rather than compile them into the application. This gives you easier access to changing or extending your application by creating or editing the XAML and making it available to your application.

In order to have the XAML files left "loose" when you compile them, you need to change the properties for the XAML file. Select the workflow file in the Solution Explorer and set the Build Action to Content and the Copy to Output Directory to Copy if newer. This will move the XAML files to the output directory when you build the application. The DynamicallyLoadingWorkflows sample includes three sample workflows.

To load one of the workflows, you use the ActivityXamlServices.Load method. This is from the System.Activities.XamlIntegration namespace. The method takes a path to a XAML file and loads it. You can then pass it on to the WorkflowInvoker to execute as normal:

```vb
Shared Sub Main()
    'load a workflow
    ' in this case based on the current tick
    ' of the clock
    Dim tickCount As Integer = 2
    Dim pick As Integer = DateTime.Now.Second Mod 3
    Dim filename As String =
        String.Format("Workflow{0}.xaml", pick + 1)
    WorkflowInvoker.Invoke(ActivityXamlServices.Load(filename))
    Console.WriteLine("Press ENTER to exit")
    Console.ReadLine()
End Sub
```

The preceding code expects three XAML files in the same directory as the executable. It randomly selects one of the three, loads it using ActivityXamlServices.Load, and executes it. You can run this multiple times to confirm that it selects the different workflows.

While this is simple example of loading the workflows dynamically, the method can be quite useful when building workflow applications. For example, you may have separate workflows based on customer type or product. You can use this method to load the correct workflow from a library of workflows as needed. In addition, as your needs change, you can update the XAML files, without having to update your application to reflect the changes.

## REHOSTING THE WORKFLOW DESIGNER

One common request when working with workflows is to enable users to create and edit their own workflows. In the past, this has been problematic because you'd then have to either recreate the functional yourself using WPF or figure out the interfaces required to get it to work. With this version of WF, however, it has become much easier.

You can host the workflow designer surface in any WPF application by creating a new instance of the WorkflowDesigner class and inserting the View property into the location of the host. The WorkflowDesigner class also contains the standard property grid available to your application using the PropertyInspectorView property.

Create a new WPF application to host the workflow designer. The main window of the application will host a collection of available controls, as well as the workflow designer and property window. The following code shows the XAML for the application:

```xml
<Window x:Class="MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:sys="clr-namespace:System;assembly=mscorlib"
    xmlns:act="clr-namespace:System.Activities;assembly=System.Activities"
    xmlns:toolbox="clr-namespace:System.Activities.Presentation.Toolbox;
    assembly=System.Activities.Presentation"
    Title="Rehosting Workflow Designer" Height="500" Width="700" >
    <Window.Resources>
```

