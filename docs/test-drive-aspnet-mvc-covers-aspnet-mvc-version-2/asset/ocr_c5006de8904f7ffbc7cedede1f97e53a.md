![](bbox=[0.136, 0.066, 0.778, 0.252])

Figure 5.5: Use HttpSessionStore to display information that is short-lived, like the newly added to-dos since login.

The view code iterates through the AddedTodos to display the items in an unordered list. This satisfies our need, and now we know what new todos we've added this session, as shown in Figure 5.5.

HttpContext can help with more than just session information. It can also be used to upload and download files. To do this, it collaborates with the action result FilePathResult.

# ## 5.5 Manipulating Files

A picture is worth a thousand words, and what better way to illustrate this than to have us upload sketches, diagrams, and photos when we create a new Thought in our application. We'll also need to view and download these images with the help of FilePathResult, an action result that streams a file from the web server to our desktop. In this section, we're going to deal with uploading an image and downloading it to be saved on our computer.

The following code is not production ready because of a security concern. When you allow users to upload files to your site, it's a best practice to have your web application save them to a directory that is not accessible over the Web. This allows you to preform some validations, such as a virus scan, before making it available for others to see. To simplify the learning here, these sorts of precautions have been skipped intentionally.