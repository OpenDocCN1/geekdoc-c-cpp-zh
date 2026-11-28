# LEVEL 44

# ASYNCHRONOUS PROGRAMMING

# Speedrun

+   - Asynchronous programming lets tasks run in the background, scheduling continuations or callbacks to happen with the asynchronous task results when it completes.
+   - The Task and Task<T> classes can be used to schedule tasks to run asynchronously: Task.Run() => { ... };
+   - You can write code to run after the task completes by awaiting the task: await someTask;
+   - You can only use the await keyword in methods that have the async keyword applied to them: async Task<int> DoStuff() { ... }

Another model of concurrent programming is asynchronous programming. In this model, you begin a long-running request and perform other work instead of waiting for it to complete. When the job finishes, you are notified and can continue onward with its results. The opposite is called synchronous programming, and it is what we have done in the rest of this book.

You use this asynchronous model in your daily life:

+   - You text a friend to see if they want to meet for lunch. You don’t stare at the screen waiting for a response, but go on with your day. When your friend responds, you get a notification on your phone and can plan the rest of your day.
+   - You order at a fast-food restaurant, then sit and talk with your family while it is prepared. When it is ready, your name or number is called out, and you get your food and eat it.
+   - When you apply for a job, you update your resume and submit your application, and then it is in the business’s hands. You go back to your life and wait for a response. In the acting world, getting called back in for a second interview or audition is given the name “callback.” That’s a word we’ll use in a programming context later in this level.

It is also helpful in various programming situations:

+   - You want to pull down leaderboard data, user data, or even a software update from a server. A network request takes time, and you don’t want the program to hang while awaiting the response.
+   - You’re saving off a small mountain of data to a file.
+   - You have a complex, long-running computation behind the scenes.