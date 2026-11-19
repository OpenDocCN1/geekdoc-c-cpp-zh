# # Chapter 12

# # Version Control

# ## 12.1 Version Control Overview

Writing software is a process: features are added gradually and software goes through multiple versions. Each new version contains new features or bug fixes. A version control system manages these versions and supports many activities related to versions, for example

+   - Create a snapshot. After a feature is completed or a bug is fixed, a software developer takes a snapshot by creating a new version.
+   - Compare different versions. Version control tools can compare different versions line-by-line. This is helpful when a feature works in an earlier version and breaks in a later version. The comparison can show what has been changed between the two versions.
+   - Roll back to an earlier version. Sometimes, too many changes are made between versions and it is difficult to identify which changes break the program. Version control allows developers to roll back to an earlier version and start from there.
+   - Share versions with collaborators. Multiple developers can work on the same program simultaneously. Each developer has a copy of the program (not shared with the other developers) and improves different parts of the program (such as adding new features). When the parts are ready (the feature is completed and tested), a developer creates a new version and share it with the other developers.

Version control is critical for anyone learning to write computer programs. Mistakes are common in programming. Version control can help manage mistakes. Both authors of this book have many years of experience hearing students saying, “Parts of my program worked yesterday. Now, nothing works. I have made many changes and I do not know which breaks the program.” If these students use version control, they can easily compare the versions and determine which changes break the program. Version control is essential in creating open-source software. Many open-source programs are developed by people that are distributed globally. They can collaborate because they use version control systems.

# ## 12.2 git and github.com

Version control systems have been through many generations, such as CVS (concurrent version system) and SVN (subversion). One of the most popular version control systems now is git. The git project describes itself as “Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.” This one sentence means many things about git:

+   - Free: Anyone can use git for any purpose at no cost.