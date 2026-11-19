# Managing Live Server Changes

Always treat any live server and Web or cloud service with the care it deserves. This means you need to appropriately time your backups and upgrades. You need to safeguard data and maintain user privacy at all times. You should manage rollouts carefully because live Android application users might rely on the app’s availability. Do not underestimate the server-side development or testing needs. Always test server rollouts and service upgrades in a safe testing environment before “going live.”

# Identifying Low-Risk Porting Opportunities

If you’ve implemented the device database we talked about previously in this chapter, now is the ideal time to analyze device similarities to identify easy porting projects. For example, you might discover that an application was originally developed for a specific class of device, but now several popular devices are on the market with similar specifications. Porting an existing application to these new devices is sometimes as straightforward as generating a new build (with appropriate versioning) and testing the application on the new devices. If you defined your device classes well, you might even get lucky and not have to make any changes at all when new devices come out.

# Application Feature Selection

When determining what features your application will support, make sure to think about the costs versus the benefits of supporting a particular feature. Adding new features is always the easy part, but removing them from your application is not. Once users become accustomed to a feature, if that feature goes missing, your users may never use your application again. They may even go as far as writing a negative review and giving your app an extremely low rating. Always make sure that a particular feature is of use to the users of your application, rather than just cluttering a user interface with things for users to do, only to realize that you should not have added a given feature in the first place.

# Summary

Android software development has evolved over time and differs in some important ways from traditional desktop software development. In this chapter, you gained some practical advice for adapting traditional software processes to Android—from identifying target devices to testing and deploying your application to the world. There’s always room for improvement when it comes to software processes. Ideally, some of these insights can help you to avoid the pitfalls new Android app companies sometimes fall into or they can help to simply improve the processes of veteran teams.