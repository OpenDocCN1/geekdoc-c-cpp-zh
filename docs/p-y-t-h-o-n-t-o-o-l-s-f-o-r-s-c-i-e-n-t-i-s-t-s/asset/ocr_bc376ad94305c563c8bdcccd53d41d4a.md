You can also export your notebook from the command line using the nbconvert tool. This tool already powers the Download as menu option, but when used in the CLI (invoked as jupyter nbconvert), you can conveniently convert a batch of notebook files to another format with a single command. To learn more, visit https://nbconvert.readthedocs.io/.

After you've downloaded your notebook in the appropriate format, you'll still need to share it. Email is one option, but for collaborative work, you'll need to include any external data files that you used. And if your notebook uses third-party packages, you'll want to share an environment or requirements file (see Chapter 2) so that those with whom you're sharing can set up an identical environment. In the following sections, we'll look at some convenient ways to share notebooks via third-party websites.

# Sharing Notebooks via GitHub and Gist

An easy and flexible way to deploy notebooks is to put them in a code repository. These sites store source code archives, provide version control to track changes, and have both public and private components. Although there are many free hosts to choose from, the most popular is GitHub.

GitHub, Inc., a subsidiary of Microsoft, is a provider of internet hosting for software development and version control using the Git program. Git lets you store the notebooks you want to share in a folder on your computer, which you can think of as a _local_ repository. To make this folder function as a repository, Git also stores snapshots (records of the state of versions at a specific point in time) and metadata in a hidden folder named `.git`. This lets it keep track of contents and changes to the files. You can also include supporting data files and folders.

The GitHub website lets you host clones of these Git repositories online for the purpose of sharing, performing collaborative Git, and providing a safe backup. You can include a `README.md` file to describe what's in the repository. Other users can download your notebooks to run and edit them. They can upload their changes using Git's version control system, which ensures your original work isn't overwritten.

To see an example repository, follow this link: https://github.com/rvaughn/Impratical_Python_Projects. Be sure to scroll down to see the README file.

You can run Git from the command line, but if you're new to the process, or just want to share notebooks, I recommend using the GitHub Desktop GUI. The Desktop website (https://docs.github.com/en/desktop/) will walk you through the steps for setting up a free account and creating your first repository. In addition, a quick online search will reveal many excellent tutorials for using GitHub.

Alternatively, if you want a fast, easy, and lightweight option for sharing a notebook, you can use GitHub Gist. Gist is basically a tool for sharing text, and because notebooks are saved in JSON format, they qualify. Gist is a simple solution for when you don't need a big repository, yet you still get Git's version control system. In fact, a gist is a Git repository, with full commit history, differences (diffs), fork and clone options, and more.