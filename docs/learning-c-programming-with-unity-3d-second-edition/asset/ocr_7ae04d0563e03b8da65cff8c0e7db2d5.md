This shows the hash IDs for the file at each change. This will help when you want to pick a specific version of a file knowing the specific hash to use to check out the file will help.

# 8.4.3 What We've Learned

Once all the merges have been made and you've tested your code to make sure that everything still works as intended, it's time to push your changes back up to the server. At this point, it's a good idea to remind your fellow programmers to get the latest version before they make too many more changes.

Communication remains the best form of code conflict resolution. Making sure that your code integrates well involves talking to everyone to make sure your changes don't stomp on something others have been working on. Everyone has his or her own coding style. C# is flexible enough to allow different philosophies to work together.

Knowing your way around git is important. Even when working independently, using Git helps a great deal every step of the way. All too often the phrase, “This was working a few minutes ago; what did I break?” will be saved by reverting a file to a previous version. Using checkout with a hash can save a lot of time. Git diff can show you what changed between check-ins, so if you checkout a specific file at a specific hash:

```
alex@kita:Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8/Assets (develop)
$ git checkout 36b7392 GitRevisited.cs
```

You can see what's different between that version and another with the following git diff command:

```
alex@kita:Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8/Assets (develop)
$ git diff 500fcd1 GitRevisited.cs
diff --git a/Assets/Chapter8/Assets/GitRevisited.cs b/Assets/Chapter8/Assets/GitRevisited.cs
index 1946902..c3e366 100644
--- a/Assets/Chapter8/Assets/GitRevisited.cs
+++ b/Assets/Chapter8/Assets/GitRevisited.cs
@@ -9,7 +9,8 @@ namespace Chapter8.4
 // Start is called before the first frame update
 void Start()
 {
 -   Debug.Log("Player One Start");
 +   Debug.Log("Player 1 Start");
 +   Debug.Log("Slashed Line");
 }

 // Update is called once per frame
```

In your Console, the + indicates added lines and the – indicates removed lines. Lines above and below the change are visible to help identify the context where the changes were made. You can also use git diff at any time to see what your current changes are.

The scenarios here are basic, but the commands are the same. There are still plenty of git commands that have not been revealed, but to do so would require an entire new book. Git is popular enough, that most questions have several answers findable through a quick internet search.

# 8.5 Recursion

> "To understand recursion, you must first understand recursion."
> —James Teal

We've studied most of the basic iteration loops. The for, while, do while, foreach, and even goto can be used to iterate through a task. Of all these options, we're left to adding them to the body of a function.