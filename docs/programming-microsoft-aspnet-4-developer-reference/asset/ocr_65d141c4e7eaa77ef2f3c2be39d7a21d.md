# Changing Culture on the Fly

To change the culture programmatically, you need to satisfy two key requirements. First, define how you'll be retrieving the culture to set. The culture can be a value you read from some database table or perhaps from the ASP.NET cache. It can also be a value you retrieve from the URL. Finally, it can even be a parameter you get via geo-location—that is, by looking at the IP address the user is using for connecting.

After you have the culture ID to set, you have to set it by acting on the current thread, as mentioned earlier. Note that the culture must be set for each request because each request runs on its own thread.

If you intend to read and set the culture as part of the page initialization work, note that the following code, which might appear obvious at first, just won't work:

```
void Page_Load(Object sender, EventArgs e)
{
    Culture = "IT";
    UICulture = "it-IT";
}
```

The Page_Load handler is fired too late to be effective. The recommended approach consists of overriding the InitializeCulture method on the Page class:

```
protected override void InitializeCulture()
{
    base.InitializeCulture();
    Culture = "IT";
    UICulture = "it-IT";
}
```

The setter method of both culture properties will then take care of setting culture information on the current thread. Setting the thread directly does work, but it's unnecessary to do so.

Changing the language on the fly as the user clicks on a link is a bit trickier. The idea is that you override the InitializeCulture method so that the page reads the language to use from global storage—for example, the ASP.NET Cache or Session.

```
protected override void InitializeCulture()
{
    base.InitializeCulture();
    UICulture = DetermineLocaleToEnforce();
}
```