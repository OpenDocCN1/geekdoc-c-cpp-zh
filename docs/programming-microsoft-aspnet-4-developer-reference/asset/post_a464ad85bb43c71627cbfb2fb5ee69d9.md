
contains a TextBox named Keyword. To make it accessible from within a target page, you add the following code to the code-behind class:

```
public TextBox KeywordControl
{
    get { return Keyword; }
}
```

The new KeywordControl property on the page class wraps and exposes the internal text-box control. In light of this code, the target page can now execute the following code:

```
Response.Write(PreviousPage.KeywordControl.Text);
```

Although you can directly expose a control reference, it is preferable that you expose just the data the posted page needs to consume. This approach is based on the Law of Demeter, which essentially states that internal details of components should not be made public unless strictly required. Another way of looking at this is in light of the "Tell, don't ask principle": your posted page gets what it needs instead of asking for a property on a control.

## Detecting Cross-Page Postings

Being the potential target of a cross-page call doesn't automatically make a target page a different kind of page all of a sudden. There's always the possibility that the target page is invoked on its own—for example, via hyperlinking. When this happens, the PreviousPage property returns null and other postback-related properties, such as IsPostBack, assume the usual values.

If you have such a dual page, you should insert some extra code to discern the page behavior. The following example shows a page that allows only cross-page access:

```
if (PreviousPage == null)
{
    Response.Write("Sorry, that's the wrong way to invoke me.");
    Response.End();
    return;
}
```

The IsCrossPagePostBack property on the Page class deserves a bit of attention. The property returns true if the current page has called another ASP.NET page. It goes without saying that IsCrossPagePostBack on the target page always returns false. Therefore, the following code is not equivalent to the one seen before:

```
if (!IsCrossPagePostBack)
{
    ...
}
```

To know whether the current page is being called from another page, you have to test the value of IsCrossPagePostBack on the page object returned by PreviousPage:

```
// PreviousPage is null in case of a normal request
if (!PreviousPage.IsCrossPagePostBack)
{
...
```

However, this code will inevitably throw an exception if the page is invoked in a normal way (that is, from the address bar or via hyperlinking, because PreviousPage is null). In the end, the simplest and most effective way to see whether a page is being invoked through cross-page postbacks is by checking PreviousPage against null.

## Redirecting Users to Another Page

In addition to the PostBackUrl property of button controls, ASP.NET provides another mechanism for transferring control and values from one page to another—you can use the Server.Transfer method.

The URL of the new page is not reflected by the browser's address bar because the transfer takes place entirely on the server. The following code shows how to use the method to direct a user to another page:

```
protected void Button1_Click(object sender, EventArgs e)
{
 Server.Transfer("target.aspx");
}
```

Note that all the code that might be following the call to Transfer in the page is never executed. In the end, Transfer is just a page redirect method. However, it is particularly efficient for two reasons. First, no roundtrip to the client is requested as is the case, for example, with Response.Redirect. Second, the same HttpApplication that was serving the caller request is reused, thus limiting the impact on the ASP.NET infrastructure.

How can you retrieve values from within the transferred page?

You can use the same programming model as for cross-page postings and rely on a non-null PreviousPage property, DLR interaction, or the @PreviousPageType directive for strongly typed access to input fields. How can a page detect whether it's being called through a server transfer or through a cross-page postback? In both cases, PreviousPage is not null, but the IsCrossPagePostBack on the PreviousPage object is true for a cross-page posting and false in the case of a server transfer.

**Important** Passing values from one page to another is a task that can be accomplished in a variety of ways—using cross-page posting, server transfer, HTML forms, cookies, or query strings. Which one is the most effective? Cross-page posting and server transfer offer a familiar programming model but potentially move a significant chunk of data through the __PREVIOUSPAGE field. Whether this information is really needed depends on the characteristics of the target page. In many cases, the target page just needs to receive a few parameters to start working. If this is the case, HTML client forms might be more effective in terms of data being moved. HTML forms, though, require an ASP-like programming model.

## Validation Controls

The first rule for writing more secure applications is ensuring you get the data right, before you actually start using it. Getting the data right requires you to pass any external input through a validation step. In ASP.NET, validation controls provide an easy-to-use mechanism to perform a variety of validation tasks, including testing for valid types, values within a given range, or required fields.

ASP.NET validation controls work on the server, but they can be configured to filter invalid input already on the client. This is accomplished using some JavaScript code that kicks in and performs validation as soon as the user tabs out of a monitored input field.

All ASP.NET validation controls inherit from the BaseValidator class which, in turn, descends from Label. All validators defined on a page are automatically grouped in the Validators collection of the Page class. You can validate them all in a single shot using the Validate method in the page class or individually by calling the Validate method on each validator. The Validate method sets the IsValid property both on the page and on the individual validator. The IsValid property indicates whether the user’s entries match the requirements of the validators. The user’s entry is validated when the Validate method is called and also whenever the page posts back.

**Note** Typical control members involved with input validation have been grouped in the IValidator interface that the BaseValidator class implements. The interface includes the Validate method and the IsValid and ErrorMessage properties.

## Generalities of Validation Controls

Each validation control references an input control located elsewhere on the page. When the page is submitted, the content of the monitored server control is passed to the associated validation control for further processing. Each validation control performs a different type of verification. Table 9-3 shows the types of validation supported by the .NET Framework.

## TABLE 9-3 Validation Controls in ASP.NET

| Validation Control | Description |
|---|---|
| CompareValidator | Compares the user's entry against a fixed value by using a comparison operator such as LessThan, Equal, or GreaterThan. It can also compare against the value of a property in another control on the same page. |
| CustomValidator | Employs programmatically defined validation logic to check the validity of the user entry. You use this validator when the other validators cannot perform the necessary validation and you want to provide custom code that validates the input. |
| RangeValidator | Ensures that the user's entry falls within a specified range. Lower and upper boundaries can be expressed as numbers, strings, or dates. |
| RegularExpressionValidator | Validates the user's entry only if it matches a pattern defined by a regular expression. |
| RequiredFieldValidator | Ensures that the user specifies a value for the field. |

Multiple validation controls can be used with an individual input control to validate according to different criteria. For example, you can apply multiple validation controls on a text box that is expected to contain an e-mail address. In particular, you can impose that the field is not skipped (RequiredFieldValidator) and that its content matches the typical format of e-mail addresses (RegularExpressionValidator).

Table 9-3 lacks a reference to the ValidationSummary control. The control does not perform validation tasks itself. Instead, it displays a label to summarize all the validation error messages found on a Web page as the effect of other validators. I'll cover the ValidationSummary control later in the chapter.

## The BaseValidator Class

## TABLE 9-4 Basic Properties of Validators

| Property | Description |
|---|---|
| ControlToValidate | Gets or sets the input control to validate. The control is identified by name—that is, by using the value of the ID attribute. |
| Display | If client-side validation is supported and enabled, gets or sets how the space for the error message should be allocated—either statically or dynamically. In the case of server-side validation, this property is ignored. A Static display is possible only if the browser supports the display CSS style. The default is Dynamic. |
| EnableClientScript | True by default; gets or sets whether client-side validation is enabled. |
| Enabled | Gets or sets whether the validation control is enabled. |
