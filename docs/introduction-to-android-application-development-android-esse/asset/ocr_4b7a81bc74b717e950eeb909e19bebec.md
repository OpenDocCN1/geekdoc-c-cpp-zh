# # Delivering Quality Applications

In this chapter, we cover tips and techniques from our years in the trenches of mobile software design and development. We also warn you—the designers, developers, and managers of mobile applications—of the various and sundry pitfalls you should do your best to avoid. Reading this chapter all at one time when you're new to Android development might be a bit overwhelming. Instead, consider reading specific sections when planning the parts of the overall design process. Some of our advice might not be appropriate for your particular project, and processes can always be improved. Ideally, this information about how Android development projects succeed (or fail) will give you some insight into how you might improve the chances of success for your own projects.

# ## Best Practices in Delivering Quality Applications

The “rules” of Android application design are straightforward and apply across all device platforms. These rules were crafted to remind us that our applications often play a secondary role on the device. Many Android devices are, at the end of the day, smartphones. These rules also make it clear that we do operate, to some extent, because of the infrastructure managed by the carriers and device manufacturers. These rules are echoed throughout the Android SDK License Agreement and third-party application marketplace terms and conditions.

The “rules” are as follows:

+   - Don’t abuse the user’s trust.
+   - Don’t interfere with device telephony and messaging services (if applicable).
+   - Don’t break or otherwise tamper with or exploit the device hardware, firmware, software, or OEM components.
+   - Don’t abuse or cause problems on operator networks (if applicable).

Now, perhaps these rules sound like no-brainers, but even the most well-intentioned developers can accidentally break them if they aren’t careful and don’t test their applications thoroughly before distribution. This is especially true for applications that leverage networking support and low-level hardware APIs on the device, as well as for those that store private user data such as names, locations, and contact information.