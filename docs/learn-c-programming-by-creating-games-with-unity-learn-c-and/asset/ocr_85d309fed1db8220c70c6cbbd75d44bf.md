comment all the code and run the script, then comment half the code, and run the script.

If the code works after this modification, it means that the bug that you are looking for is within the code that has just been commented; otherwise the error is probably in the code that has not yet been commented. Following this modification, we just need to comment half of the portion of the code where you think the error is.

So, by successively commenting more specific areas of our code, you locate the bug relatively quickly. This process is often called dichotomy (as we successively divide a code section into two). It is usually very effective to debug your code because the number of iterations (iteratively dividing parts of the code in two) is more predictable and also potentially less time-consuming. For example, for 100 lines of codes, we can successively narrow down the issue to 50, 25, 12, 6, and 3 lines. Between five and six iterations would be necessary in this case compared to checking 100 lines individually.

Creating a script Now that we have gone through an overview of the best coding practices, it is time to create your first script; so let’s get started!

Please launch Unity.

Create a new Project | New

Create a new scene | New

Let’s create a new script:

In the Project window, click once on the Assets folder.

Create a new folder where you will be able to store your scripts (this is not compulsory but it will help to organize your scripts) by selecting Create | Folder from the Project window.