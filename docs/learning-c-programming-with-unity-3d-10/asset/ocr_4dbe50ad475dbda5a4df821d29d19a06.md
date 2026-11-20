# 5.15.1. Modern Version Control

Today, there are many different version control systems used by software engineers. You may have heard of the term Open source, which is a general term used to describe hardware, or software that has been made publicly available for modification or use.

With open source software, a legally binding agreement is made between the creators of the original code base to the community at large to allow for use and distribution of the concepts and systems that have been made public. Open source software, in particular, is often distributed on what is called a repository.

Public repositories, or repos, like GitHub, SourceForge, and BitBucket, offer free storage space and version control options. GitHub uses a commonly used software called Git, so it has become a popular free service for many open and closed source projects.

Closed source projects are private repositories used by studios to retain the rights to their code and keep their project secret. Large companies and games are usually closed source projects, which protects their intellectual property and keeps their systems and methods out of the public domain.

# 5.15.2. The Repository

A repository is a central location where revisions of code and the most current version of the code can be found. A repo stores a code base. Many publicly available repositories allow for contributions by any number of users. These changes can be submitted and integrated into the code base to fix bugs and allow for the community at large to help solve complex problems.

A repository can also be made private on a local server for internal development. This limits access to those who can communicate with the server. Most game studios tend to keep their code and methods secret from the public.

A private repo can also be useful for a solitary developer. Source control is useful for many different situations. As a solitary developer, it's all too easy to make a change and break everything. It's also easy to forget what the code looked like before everything broke. If you had a backup to refer to, a fix will come easier, by reverting to a previous version of the project. Source control for an individual can be indispensable for this reason.

Your code base includes every C# file you've written along with any supporting text files that your code might reference. Source control is not limited to text. Binary files like audio clips and textures can also retain revision history.

Source control has been around for quite some time. It's difficult to say when the history of source control began, but you can assume it's been around for nearly as long as using text to write software on a computer has been around.

Today, many professionals use the likes of Perforce or possibly Microsoft's Team Foundation Server. Though capable, they're both quite expensive. On the free side, in terms of cost, there are many alternatives for the independent game developer. Among the most common are SVN, GIT, and Mercurial. Each system involves a slightly different philosophy, giving each one different advantages.

The general idea behind source control involves setting up another computer as a server to host your code base. The host can be on the Internet, usually provided free of cost. The host can also be a personal computer you've set up at home. If the host is connected to the Internet, the contents are usually available to the public, such as the files provided for this book.

It's also handy to keep a backup of your work on a separate computer. A simple NAS, or network attached storage, device might be all you need. A NAS is a small box that looks a bit like an external hard disk. You can plug it into your home WiFi router, stream music and video from it, and use it to host your source control software. A quick Internet search for “Git on a NAS” or “SVN on a NAS” will turn up some results on how this can be done.

Binary files are called so because they contain computer-formatted binary data. Binary data complicates source control because revisions of a binary file cannot be merged together. In general, source code works only on text files.