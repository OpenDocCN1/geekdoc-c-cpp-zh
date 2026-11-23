3. Now that the reference has been created for the code, it is possible to program against that API. Figure 5-3 shows programming against the API exposed by the web service.

![](bbox=[0.13, 0.16, 0.57, 0.42])

FIGURE 5-2

![](bbox=[0.58, 0.26, 0.92, 0.42])

FIGURE 5-3

Now that this is set up, take a look at Listing 5-5.

```
LISTING 5-5: Calling an ASMX service

public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    Calculate.TouchUpInside += delegate(object sender, EventArgs e) {
        string TempC = TempInC.Text;
        www.w3schools.com.TempConvert tc = new www.w3schools.com.TempConvert();
        AsyncCallback ac = new AsyncCallback (FarenheitCallback);
        tc.BeginCelsiusToFahrenheit (TempC, ac, tc);
    };
    TempInC.EditingDidEndOnExit += delegate(object sender, EventArgs e) {
        TempInC.ResignFirstResponder();
    };
    window.MakeKeyAndVisible ();
    return true;
}

private void FarenheitCallback (IAsyncResult iar)
{
    www.w3schools.com.TempConvert tc = (www.w3schools.com.TempConvert)iar.AsyncState;
    string fahren = tc.EndCelsiusToFahrenheit (iar);
    InvokeOnMainThread (delegate {
        TempInf.Text = fahren;
    });
    Console.WriteLine("Temp: " + fahren);
}

Found in the ConsumeASMXWebService/Main.cs file of the download
```