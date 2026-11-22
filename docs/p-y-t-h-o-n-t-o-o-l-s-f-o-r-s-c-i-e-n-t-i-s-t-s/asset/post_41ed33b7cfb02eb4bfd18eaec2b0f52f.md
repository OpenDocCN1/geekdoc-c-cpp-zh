
You can also export your notebook from the command line using the nbconvert tool. This tool already powers the Download as menu option, but when used in the CLI (invoked as jupyter nbconvert), you can conveniently convert a batch of notebook files to another format with a single command. To learn more, visit https://nbconvert.readthedocs.io/.

After you've downloaded your notebook in the appropriate format, you'll still need to share it. Email is one option, but for collaborative work, you'll need to include any external data files that you used. And if your notebook uses third-party packages, you'll want to share an environment or requirements file (see Chapter 2) so that those with whom you're sharing can set up an identical environment. In the following sections, we'll look at some convenient ways to share notebooks via third-party websites.

## Sharing Notebooks via GitHub and Gist

An easy and flexible way to deploy notebooks is to put them in a code repository. These sites store source code archives, provide version control to track changes, and have both public and private components. Although there are many free hosts to choose from, the most popular is GitHub.

GitHub, Inc., a subsidiary of Microsoft, is a provider of internet hosting for software development and version control using the Git program. Git lets you store the notebooks you want to share in a folder on your computer, which you can think of as a _local_ repository. To make this folder function as a repository, Git also stores snapshots (records of the state of versions at a specific point in time) and metadata in a hidden folder named `.git`. This lets it keep track of contents and changes to the files. You can also include supporting data files and folders.

The GitHub website lets you host clones of these Git repositories online for the purpose of sharing, performing collaborative Git, and providing a safe backup. You can include a `README.md` file to describe what's in the repository. Other users can download your notebooks to run and edit them. They can upload their changes using Git's version control system, which ensures your original work isn't overwritten.

To see an example repository, follow this link: https://github.com/rvaughn/Impractical_Python_Projects. Be sure to scroll down to see the README file.

You can run Git from the command line, but if you're new to the process, or just want to share notebooks, I recommend using the GitHub Desktop GUI. The Desktop website (https://docs.github.com/en/desktop/) will walk you through the steps for setting up a free account and creating your first repository. In addition, a quick online search will reveal many excellent tutorials for using GitHub.

Alternatively, if you want a fast, easy, and lightweight option for sharing a notebook, you can use GitHub Gist. Gist is basically a tool for sharing text, and because notebooks are saved in JSON format, they qualify. Gist is a simple solution for when you don't need a big repository, yet you still get Git's version control system. In fact, a gist is a Git repository, with full commit history, differences (diffs), fork and clone options, and more.

When you create a gist, you have the option to add multiple files but with limits. For example, to add an Excel spreadsheet, you'll need to save it as a comma-separated values (CSV) file. Likewise, you can't add image files. Nor can you add directories. So, if your project is data heavy, you'll probably want to create a full GitHub repository using GitHub Desktop or Git with the command line.

Given that our geyser.ipynb notebook is simple and stand-alone, let's add it to Gist. First, go to the website at https://gist.github.com/. If you already have a GitHub account, click Sign in on the right side of the Gist banner (Figure 5-27). Otherwise, click Sign up to create a free account.

![](img/3b0a354c7b79ca72ad906e36596b24ff_159_0.png)

Figure 5-27. The GitHub Gist startup banner

After you sign in, click the plus sign (+) on the banner (Figure 5-28) to create a gist.

![](img/3b0a354c7b79ca72ad906e36596b24ff_159_1.png)

Figure 5-28. The GitHub Gist banner after sign-in

In the next window, you'll see a large blank area for adding text (Figure 5-29). You'll also be prompted to add a filename with extension. Enter geyser.ipynb and then, in the Gist description box, enter Old Faithful eruption notebook.

![](img/3b0a354c7b79ca72ad906e36596b24ff_159_2.png)

Figure 5-29. The Gist creation page

Now for the fun part. In the file explorer for your operating system, navigate to the `geyser.ipynb` file that we built earlier and drag and drop it into the blank text box area in the Gist creation page. You should see the JSON text file for your notebook (Figure 5-30).

![](img/3b0a354c7b79ca72ad906e36596b24ff_160_0.png)

Figure 5-30: The results of dragging and dropping the notebook into Gist

Finish by clicking the arrow on the green button in the lower right to see the save options. You can create a private (secret) or public gist (Figure 5-31). With the secret option, only people who know your URL can see the contents. Let's keep this between us, so click **Create secret gist**.

![](img/3b0a354c7b79ca72ad906e36596b24ff_160_1.png)

Figure 5-31: The options for creating a gist

> **NOTE** If someone guesses or accidentally discovers the URL to a secret gist, they'll be able to see it. For better security, you'll need to use GitHub Desktop or Git to create a private repository (see "Creating Your First Repository Using GitHub Desktop" at https://docs.github.com/).

After a few seconds, you should see the notebook fully rendered as a static HTML file. Output such as the violin plot will show up only if the notebook was executed prior to saving. If you scroll down, you'll see a box for adding comments. If you scroll to the top, you'll see icons for actions such as deleting or editing files, as illustrated in Figure 5-32.

to the JSON format (Figure 5-30). Although it's possible to edit this text and change the notebook, I doubt you'll want to. Let's look at some other options.

![](img/3b0a354c7b79ca72ad906e36596b24ff_161_0.png)

Figure 5-32. Options for working with the gist

By clicking the **Download ZIP** button, users can download your gist as a folder on their machine, where they can edit and run the notebook. The Embed pull-down menu provides options for embedding the gist in a website (such as a blog post), copying a sharable link, or cloning the gist. The embed option works in any text field that supports JavaScript. To the left of the **Download ZIP** button, there's an icon for saving the gist to your computer and using it in GitHub Desktop.

> > **NOTE** If your main reason for sharing notebooks on GitHub is to work collaboratively on the notebook's content, you should clear the output from your notebook before adding it to the repository. This will make it easier to track changes to the code. To learn more, visit https://mg.readthedocs.io/git-jupyter.html.

To see the full documentation for Gist, visit https://docs.github.com/en/github/writing-on-github/editing-and-sharing-content-with-gists/creating-gists/. There's also a notebook extension, called gist4b, for creating gists (https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/gist_st/readme.html).

With your notebooks in a repository, you'll have additional options for distributing them. Let's look at some of the most popular.

## Sharing Notebooks via Jupyter Notebook Viewer

Jupyter nbviewer, or Notebook Viewer, is a free service for rendering GitHub-hosted notebooks online. It's useful for when the GitHub rendering engine has difficulty, such as with large notebooks, using a mobile device, or using some JavaScript-based libraries. Colleagues and stakeholders can use nbviewer to view inputs and outputs, but to execute code, they must download the notebook to a local Jupyter installation.

To use nbviewer, you simply launch the website (https://nbviewer.jupyter.org/) and paste the notebook's URL into a text box (Figure 5-33). This renders the notebook as a static HTML web page and gives you a stable link to that page that you can share with others. This link will remain active so long as the notebook location in the GitHub repository doesn't change.
