![](bbox=[0.45, 0.1, 0.6, 0.46])

Figure 10.5 A depiction of performing ancestral navigation within an Android application.

the last Activity added to the stack. In addition, if the user were to press the Home button instead, the task would then move itself and the activities to the background. The task may be resumed by the user at a later time, as moving it to the background does not destroy the Activity or task.

**Tip**

You may customize the default behavior of activities in the back stack. To learn how this can be done, you should read the following Android documentation: http://d.android.com/guide/components/tasks-and-back-stack.html#ManagingTasks.

# Navigating with Fragments

We have covered extensively how the various navigation scenarios work when using activities. With fragments, let’s just say that how navigation should be handled depends. If you have implemented a descendant ViewPager with fragments, and there are dozens or potentially hundreds of fragments that a user could page through, it is probably not a good idea to add each of the fragments to the back stack just to give the user the ability to navigate back up to its ancestor Activity. If so, and the user has a habit of using the Back button rather than the up button, he or she may become extremely frustrated at having to