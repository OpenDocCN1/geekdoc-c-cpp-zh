

can be extremely difficult convincing visitors who are not used to paying for websites to pony up the money every month just to use yours. There is also the issue of competing websites that can easily offer their own free advertising-supported version of an online fitness tracker.

For the purposes of this book and the sample application you’ll develop both an advertising-based solution using Google AdSense as well as a paid monthly subscription version using PayPal. The main reason for this is so that you can see how to incorporate both possible solutions into the FitnessTrackerPlus sample application. In your own applications, it may very well make more sense to choose one or the other. Alternatively, you can make use of a hybrid approach where you start off the site free to all users, generating revenue through advertisements and then, after the site gains in popularity, add some premium features for which some users may feel it is acceptable to pay. This results in a site that combines advertisements and monthly subscription fees.

## SOLUTION

This “Solution” section covers the development of two separate revenue-generating solutions for FitnessTrackerPlus. First, you will see how to modify the application to display advertisements from the Google AdSense program. Following this discussion, you will also see how to set up a recurring monthly subscription system through PayPal. This alternate version of FitnessTrackerPlus will rely on members paying a $ dollar monthly fee in order to use the site.

## Google AdSense

The first revenue-generating solution that you should concentrate on is the pay-per-click advertising system. In the “Design” section, the decision was made to make use of the Google AdSense program to display ads on the food, exercise, and measurement log pages of FitnessTrackerPlus. Let’s take a quick look at how to get enrolled in the AdSense program and then look at what code modifications are required in order to incorporate the targeted ads into FitnessTrackerPlus.

## Getting Started with AdSense

Getting started with AdSense is a fairly painless process. First you visit the main Google AdSense page at http://www.google.com/adsense. From there, you visit the link to the sign-up page. The registration shown in Figure 11-2 is pretty straightforward and consists of the usual fields you would expect to see a name, an address, such as N, A, and so on.

At this point, you enter the name of the site that will link to this AdSense account. As you can see from Figure 11-2, FitnessTrackerPlus.com is linked to the account. An interesting feature of AdSense is that during the initial registration step, you link an existing site with this particular AdSense account. However, there is no limit to how many additional sites you can link to this account. This means that if you choose to develop multiple sites, or even if you have an existing blog, you can add those sites during a later step and have targeted ads displayed on those sites as well. Google will pay you for ads clicked on any of your sites that have been linked with this AdSense account.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_451_0.png)

FIGURE 11-2

After you have successfully registered for a new AdSense account, the next step is to create the JavaScript responsible for displaying the targeted ads:

- 1. Click the AdSense Setup tab and select the AdSense for Content selection to view advertising layouts for websites.

- 2. You are presented with the choice to follow the AdSense for Content wizard or view all possible advertisement selections in a single page. I usually prefer the single-page route so that is what I will be covering here. Set this option.

- 3. Decide whether you want to display Ad units or Link ads. Ad units are usually advertisements in the form of a banner and have a variety of sizes available. These advertisements are displayed either as text only or as image-based ads. Link units are simply a vertical list of hyperlinks that, when clicked, lead the user to the website of the product being advertised. Link units can offer a nice unobtrusive way to display advertisements on the site. Because you have a pretty large banner area available on the FitnessTrackerPlus log pages, you might as well go with the Ad units.

- 4. Ad units come in a variety of shapes and sizes. Figures 11-3 and 11-4 show some of the various text-based available ad formats. Figure 11-5 shows some of the same image-based formats.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_452_0.png)

FIGURE 11-3

After looking at the various options, the best fit for FitnessTrackerPlus is probably the 160x600-wide skyscraper format. An advertisement this size will fit nicely in the area that has been reserved under the GlobalCalendar control. Although most people will go with the text-based ads for FitnessTrackerPlus, you will be using image-based advertisements only. The hope is that any advertisements that appear on FitnessTrackerPlus will be fitness-related and because fitness is an image-based industry, showing image-based advertisements may help increase the overall click-through rate.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_453_0.png)

FIGURE 11-4

![](img/48bd489c833bd759ce4dd6ba5f9656fe_453_1.png)

FIGURE 11-5

- 5. Once you have selected the appropriate ad format, you can then click the Submit and Get Code button. This takes you to another screen that contains the JavaScript code required to generate and display the advertisements. The following code shows the JavaScript generated for the 160x600-wide skyscraper ad that will display on the log pages.

```
<script type="text/javascript">
<!--
google_ad_client = "YOUR ADSENSE ID GOES HERE";
/* 160x600, created 10/10/09 */
google_ad_slot = "THIS WILL BE DEPENDENT ON YOUR GOOGLE AD CLIENT ID";
google_ad_width = 160;
google_ad_height = 600;
//-->
</script>
<script type="text/javascript"
src="http://pagead2.googlesyndication.com/pagead/show_ads.js">
</script>
```

One element of the generated code that differs for you is the google_ad_client field. This field is specific and unique to every AdSense account, so yours will be different. Now that you have the code required to display the ads, it’s time to figure out a way to incorporate them in the FitnessTrackerPlus application. Let’s fire up Visual Studio and get started.

## Displaying Advertisements in FitnessTrackerPlus

Getting the ads to display in FitnessTrackerPlus requires modifications in a few areas. If you recall from the public journal feature, the trick for getting HTML comments to display on the public journal page is to add an absolutely positioned DIV element to the FitnessTrackerPlus.aspx page and then to manipulate the position and visibility of it from the Silverlight code behind. You’ll make use of the same technique to display the Google ads:

- 1. Add a new DIV element called google_ads to the FitnessTrackerPlus.aspx page, as shown in the following code.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_454_0.png)

```
<div id="google_ads" style="position:absolute;top:0px;left:0px;
display:none;">
<script type="text/javascript">!--
google_ad_client = "*YOUR GOOGLE AD CLIENT ID GOES HERE*";
// 160x600, created 10/10/09 /
google_ad_slot = "THIS WILL BE DEPENDENT ON YOUR
GOOGLE AD CLIENT ID";
google_ad_width = 160;
google_ad_height = 600;
//-->
</script>
<script type="text/javascript"
src="http://pagead2.googlesyndication.com/pagead/show_ads.js">
</script>
</div>
```

Code snippet FitnessTrackerPlus.aspx located in the FitnessTrackerPlus_AdSense project

- 2. As discussed in the “Design” section, you want these advertisements to display on the food, exercise, and measurement log pages. Let’s start with the food log page. In the following code, a placeholder Grid control called AdArea is added just below the GlobalCalendar declaration. The code behind makes sure that the google_ads DIV has its position updated so that it overlays this placeholder Grid control.

