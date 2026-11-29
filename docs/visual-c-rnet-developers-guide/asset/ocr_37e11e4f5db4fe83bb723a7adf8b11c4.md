![](bbox=[0.22, 0.09, 0.65, 0.32])

Notice that you can select a number of stock events in the Event Name field. Choose Click from the list and click Finish. That's all you need to do to add a stock event.

# Defining the Property Pages

Now it's time to add some functionality to the default property page. You access it by double-clicking IDD_PROPPAGE_PBUTTON1 in the Dialog folder of Resource View. Developers use the property page for a variety of purposes—most of them configuration oriented.

There are two standard sizes of the property page supported by Visual C++. The small size, which is the default for an ActiveX control, is 250x62. This is going to be too small for our purposes, so we'll need to resize it to the large property page size of 250x110. Make sure you use one size or the other when creating a control. Nothing bad will happen if you don't use a standard size, but users get warning messages saying that you didn't use a standard-sized property page.

What we'll do now is add a method for defining standard button types to the page, as shown in Figure 6-1. These are radio buttons. You'll need ten of them. (Don't worry about how to configure them just now; I'll tell you how in the paragraphs that follow.) Each radio button should have a different ID so that you can detect which one the user clicks (see the ID field on the General page of the Radio Button Properties dialog).

![](bbox=[0.19, 0.67, 0.62, 0.79])

Figure 6-1: The Property Page dialog allows the user to create standard button types in addition to the on/off button.

You'll need to make a few subtle changes to your radio buttons before they look like the ones in Figure 6-1. First, select True for the Push-like property of each button. You'll also