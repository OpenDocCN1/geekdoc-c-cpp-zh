+   - What the most popular usage patterns and trends are
+   - What the least popular usage patterns and features are
+   - What devices (determined by application versioning or other relevant metrics) are the most popular

Often, you can translate these figures into rough estimates of expected sales, which you can later compare with actual sales figures from third-party marketplaces. You can streamline and, for example, make the most popular usage patterns the most visible and efficient in terms of user experience design. Sometimes you can even identify potential bugs, such as features that are not working at all, just by noting that a feature has never been used in the field. Finally, you can determine which device targets are most appropriate for your specific application and user base.

You can gather interesting information about your application from numerous sources, including the following:

+   - Google Play sales statistics, ratings, and bug/crash reports, as well as those available on other distribution channels.
+   - Application integration with statistics-gathering APIs such as Google Analytics or other third-party application monitoring services.
+   - For applications relying on network servers, quite a lot of information can be determined by looking at server-side statistics.
+   - Feedback sent directly to you, the developer, through email, user reviews, or other mechanisms made available to your users.

> **Tip**
> 
> Never collect personal data without the user's knowledge and consent. Gathering anonymous diagnostics is fairly commonplace, but avoid keeping any data that can be considered private. Make sure your sample sizes are large enough to obfuscate any personal user details, and make sure to factor out any live QA testing data from your results (especially when considering sales figures).

# Designing for Easy Updates and Upgrades

Android applications can easily be upgraded in the field. The application update and upgrade processes do pose some challenges to developers, though. When we say updating, we mean modifying the Android manifest version information and redeploying the updated application on users’ devices. When we say upgrading, we mean creating an entirely new application package with new features and deploying it as a separate application that the user must choose to install and that does not replace the old application.