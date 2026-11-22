
In addition to PEP 257 and NumPy, there are other docstring formats that you can follow. Google has its own format and an excellent style guide (https://google.github.io/styleguide/pyguide.html). You can see examples of this style at https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example-google.html. In addition, reStructuredText is a popular format used mainly in conjunction with a tool called Sphinx. Sphinx uses docstrings to generate documentation for Python projects in formats such as HTML and PDF. If you've ever read the docs (https://readthedocs.org/) for a Python module, you've seen Sphinx in action.

## Running the Analysis

To see how checking docstrings with Spyder works in practice, let's write some docstring-challenged code. Open the text editor, enter the following, and save it as test_docs.py (you can do this in the 00f Spyder project from the previous chapter or somewhere else):

```
class Volcano():
    'A volcano object'
    def __init__(self, name, classification, active):
        """sdfs"""
        self.name = name
        self.classification = classification
        self.active = active

    def erupt(self):
        'lsjlj'
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nRUMBLE!\n")

    def pyroclastic_cloud(self):
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nWHOOSH!\n")

mountain = Volcano('Krakatoa', 'stratovolcano', True)
mountain.erupt()
mountain.pyroclastic_cloud()
```

Hopefully, you've noticed several documentation errors here, but if you haven't, don't despair. Spyder will find and flag these for you. To start, on the top toolbar, click Source. This will produce the menu shown in Figure 14-5.

![](img/3b0a354c7b79ca72ad906e36596b24ff_426_0.png)

### Figure 14-3: The Source menu from Spyder's top toolbar

Be sure that the Show docstring style warnings checkbox is selected, and then, at the bottom of the menu, click the Run code analysis option (or press the F8 shortcut). The code analysis pane should appear (Figure 14-4).

![](img/3b0a354c7b79ca72ad906e36596b24ff_426_1.png)

### Figure 14-4: The code analysis pane with messages related to the docstrings

Click the right-facing arrow (>) symbol next to the Convention heading to expand the style messages for code and docstrings. In the test_doc.py example, we're missing two recommended docstrings: one for the entire program, called the module docstring, and one for the pyroclastic_cloud method.

The messages in the code analysis pane are from the code linting tool and lack granularity with respect to docstrings. To see specific documentation errors, hover your cursor over the orange triangles to the left of the line numbers in the text editor (Figure 14-5). You'll see multiple error codes along with their descriptions.

![](img/3b0a354c7b79ca72ad906e36596b24ff_427_0.png)

### Figure 14-5: The code analysis messages for Line 1

The message about the missing module docstring is repeated, but with a different error code than in the code analysis pane. Then, for the Volcano class definition, there are messages flagging a missing blank line, the incorrect use of quotes, and the need for a period at the end of the docstring. If you hover your cursor over the Line 3 triangle, which refers to the __init__() method, you'll see a window with similar errors (Figure 14-6).

![](img/3b0a354c7b79ca72ad906e36596b24ff_427_1.png)

### Figure 14-6: The code analysis messages for Line 3

Note that the tool checks for the *presence* of a summary description, but it doesn't evaluate the *content* of the description. A nonsensical summary such as """sfdsd""" will pass the test. Spyder's code analysis tool is a great way to ensure that your code, and its documentation, conform to Python community standards.

## TEST YOUR KNOWLEDGE

- 5. Which of the following help you access docstrings?
  - a. The __doc__ special attribute
  - b. help()
  - c. The Spyder Help pane
  - d. All the above

- 6. Import the built-in `itertools` module and get help on its product() method.

- 7. Which Python Enhancement Proposals provide guidance on code documentation?
  - a. PEP 248
  - b. PEP 8
  - c. PEP 549
  - d. PEP 257

- 8. Which of the following make docstrings accessible to automatic help tools?
  - a. Use of triple quotes
  - b. Description of input and output data types
  - c. That it immediately follows a def statement
  - d. Final triple quote followed by a space

- 9. Spyder's code analysis tool can check your docstrings for conformity to:
  - a. PEP 8 conventions
  - b. PEP 257 and Google conventions
  - c. PEP 8 and Google conventions
  - d. PEP 257 and NumPy conventions

- 10. Write a docstring for the Frigate class defined in the `ships.py` program from Chapter 13.

## Summary

Good documentation maximizes the usability of your code as well as its maintainability over time. In the Python community, well-written code is synonymous with well-documented code. Comments and docstrings let you add human language to programs to fill in any explanatory gaps about their purpose, meaning, and usability.

Comments represent non-executable notes for annotating code or for temporarily commenting-out lines so that they don’t run. You should use comments sparingly to explain your intent, capture important programming lessons learned, provide warnings, include legal information such as for license and copyright data, specify units, and so on. Most comments occupy a single line, or are placed inline, and start with a # symbol. Multiline comments can use triple-quotes for readability.

Docstrings are special triple-quoted strings that occur at the top of a module or immediately after a class or def statement. They provide a user with an overview of what the code does and how to use it, and you can access them using automatic help tools. You should use docstrings with every module, class, method, and function, and these should be kept up to date as the code changes.

Various tools can help you check that your docstrings are up to date and well formatted. With the built-in doctest module, you can embed testable cases in docstrings. These let you check that code updates don’t change expected behaviors. They can also provide example use cases for new users. The Spyder IDE includes a tool for checking your docstrings against the PEP 257 and NumPy guidelines. The results are displayed in the code analysis pane and along the margin of the text editor, adjacent to the problem lines.

## PART III

### THE ANACONDA ECOSYSTEM

The Python scientific ecosystem is robust, which means it attempts to satisfy the same needs in multiple ways. As discussed in this book’s introduction, this can lead to a bewildering maze of packages and tools for users to negotiate. It’s easy to become overwhelmed by the literally thousands of Python packages available to you through conda and conda-forge.

Fortunately, only a few packages are considered essential to scientific work. These libraries form the basic Python ecosystem for scientific research and are shown, with a few overlapping, ancillary, and competing libraries, in Figure III-1 (PyCharm and Spyder, for example, are similar programming tools available through Anaconda).

At the core of this ecosystem is Python. In Figure III-1, at the outer edge, Anaconda coils around Python and the other libraries and tools to help you use them efficiently. Between Python and Anaconda are several rings, or layers, meant to convey that some libraries are built atop others.

The outer two rings hold tools that help you to write code, run code, and review the output. These include the (by-now-familiar) Jupyter Qt console, Jupyter Notebook, Spyder, and JupyterLab.

The innermost three rings hold some of the many scientific and plotting libraries available through Anaconda. We’ll take a quick look at many of these in Part III so that you can become conversant on what they do, why you need them, and how you might choose among overlapping or competing versions. In Part IV, we’ll take a deeper—though not comprehensive—dive into some of the more important ones.
