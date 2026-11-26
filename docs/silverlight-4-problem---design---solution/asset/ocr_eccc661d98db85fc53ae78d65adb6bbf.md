can be extremely difficult convincing visitors who are not used to paying for websites to pony up the money every month just to use yours. There is also the issue of competing websites that can easily offer their own free advertising-supported version of an online fitness tracker.

For the purposes of this book and the sample application you’ll develop both an advertising-based solution using Google AdSense as well as a paid monthly subscription version using PayPal. The main reason for this is so that you can see how to incorporate both possible solutions into the FitnessTrackerPlus sample application. In your own applications, it may very well make more sense to choose one or the other. Alternatively, you can make use of a hybrid approach where you start off the site free to all users, generating revenue through advertisements and then, after the site gains in popularity, add some premium features for which some users may feel it is acceptable to pay. This results in a site that combines advertisements and monthly subscription fees.

# SOLUTION

This “Solution” section covers the development of two separate revenue-generating solutions for FitnessTrackerPlus. First, you will see how to modify the application to display advertisements from the Google AdSense program. Following this discussion, you will also see how to set up a recurring monthly subscription system through PayPal. This alternate version of FitnessTrackerPlus will rely on members paying a $ dollar monthly fee in order to use the site.

# Google AdSense

The first revenue-generating solution that you should concentrate on is the pay-per-click advertising system. In the “Design” section, the decision was made to make use of the Google AdSense program to display ads on the food, exercise, and measurement log pages of FitnessTrackerPlus. Let’s take a quick look at how to get enrolled in the AdSense program and then look at what code modifications are required in order to incorporate the targeted ads into FitnessTrackerPlus.

# Getting Started with AdSense

Getting started with AdSense is a fairly painless process. First you visit the main Google AdSense page at http://www.google.com/adsense. From there, you visit the link to the sign-up page. The registration shown in Figure 11-2 is pretty straightforward and consists of the usual fields you would expect to see a name, an address, such as N, A, and so on.

At this point, you enter the name of the site that will link to this AdSense account. As you can see from Figure 11-2, FitnessTrackerPlus.com is linked to the account. An interesting feature of AdSense is that during the initial registration step, you link an existing site with this particular AdSense account. However, there is no limit to how many additional sites you can link to this account. This means that if you choose to develop multiple sites, or even if you have an existing blog, you can add those sites during a later step and have targeted ads displayed on those sites as well. Google will pay you for ads clicked on any of your sites that have been linked with this AdSense account.