(or something else such as a List) to members of the Personnel department thus avoiding the need to also create a SharePoint group for the same set of people.

Usually, that is a clear-cut situation, but what happens, for instance, if the AD team put the boss of the Personnel group in her own AD group (because she has more powers than her staff) and doesn't tell the SharePoint Administrator? Then, unless they have also left her in the standard Personnel AD group, she will no longer have access to the SharePoint sites her people can still access.

A worse example is the case in which an AD group doesn't exist. Then the SharePoint Administrator needs to inform the AD team that he wants a new AD group to be created. The AD team might create groups only on a weekly basis, so the SP Administrator needs to wait patiently until that happens, in the meantime, no doubt receiving emails saying, “Why haven’t you done this yet?” The SP Administrator can only give access rights to the SharePoint site when the AD group is available, so he either has to waste time checking if it’s there or wait for an email from the AD team saying they’ve done it.

A similar situation is if a user needs to be given rights to the site. The SP administrator knows which group or groups to add the user to but the AD team might not. Again the process goes from the user’s boss to the SP administrator who needs to contact the AD team, and so on.

Faced with this kind of time delays and additional bureaucracy, it’s often the case that the SharePoint Administrator will create a SharePoint group to solve the problem.

Rather than having a mixture of SharePoint groups and AD groups used for the same SharePoint site, it might well be advisable to always use SharePoint groups for all SharePoint access rights and let the AD team take care of access rights to network systems. However, a final decision on this needs to be based on the internal routines of a company (and also invariably on how well the SP administrator and the AD people work together). Here, we use only SharePoint groups.

# Summary

This hour looked at the rights users have when they access sites and how these rights can be specified. We created users local to the server, assigned these to existing SharePoint groups, and then created a new SharePoint group with a different set of permissions.