![](bbox=[0.22, 0.08, 0.74, 0.31])

# Figure 6.27. Screenshots of a secure messenger app using the encryption and decryption service.

The C# code behind the MainPage.xaml.cs of the application, which includes the encryption function, is given as follows:

```
namespace EncryptDecryptApp {
public partial class MainPage : PhoneApplicationPage {
public string msgEncrypted;
public MainPage() // Constructor { InitializeComponent(); }
protected override void
OnNavigatedTo(System.Windows.Navigation.NavigationEventArgs e) {
base.OnNavigatedTo(e); // try to receive msg from another page
string msg = "";
// Retrieve the string that is passed in the navigation URI
if (NavigationContext.QueryString.TryGetValue("msg", out msg))
textBlock1.Text = msg; // put the received data in TextBox
}
private void Encrypt_Click(object sender, RoutedEventArgs e) {
string msg1 = textBox1.Text;
encryption.ServiceClient prxyEncryption = new
encryption.ServiceClient();
prxyEncryption.EncryptCompleted += new
EventHandler<EncryptCompletedEventArgs>(prxyEncryption_EncryptAsync);
prxyEncryption.EncryptAsync(msg1); // call encryption service
EventHandler<System.ComponentModel.AsyncCompletedEventArgs>
(prxyEncryption_CloseCompleted);
}
private void prxyEncryption_EncryptAsync(object sender,
EncryptCompletedEventArgs e) {
textBlock1.Text = e.Result;
}
private void send_Click(object sender, RoutedEventArgs e) {
```