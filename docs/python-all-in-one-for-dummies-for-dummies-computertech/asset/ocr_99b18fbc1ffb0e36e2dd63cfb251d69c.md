style consistency will become more apparent, and you'll find it easier and easier to read and understand other people's code, which is an excellent way to learn coding yourself.

We'll fill you in on Python coding style as we go along in this book. Trying to read about it before actually working on it is sure to bore you to tears. So for now, any time you hear mention of PEP, or especially PEP 8, remember that it's a reference to the Python Coding Style Guidelines from the Python.org website, and you can find it any time you like just by googling pep 8.

Truthfully, this PEP 8 business can be a kind of double-edged sword for learners. On one hand, you don't want to learn a bunch of bad habits only to discover you have to unlearn them later. On the other hand, the formatting demands of PEP 8 are so strict many learners get frustrated just trying to get the stuff to work without having to worry about blank spaces, upper-/lowercase letters, and other details.

To deal with all of this, we will be following and explaining PEP 8 conventions as we go along. You can take it a step further, if you like, by configuring PyLint to help you along. PyLint is a tool that comes with Anaconda that makes suggestions about your code as you're typing. Follow these steps to turn on Pylint and PEP 8 now if you'd like to take it for a spin:

+   1. On the Mac menu, click Code; in Windows, click File on the menu.
+   2. Choose Preferences -> Settings.
+   3. Click Workspace Settings.
+   4. Click the three dots near the top-right of the settings and choose Open Settings.json.
+   5. Click Workspace Settings.
+   6. In the Search Settings box, type pylint.
+   7. Touch the mouse pointer to python.linting.enabled, and if that option isn't enabled, click it and select True to enable linting.
+   8. Scroll down and touch the mouse pointer to python.linting.pep8Enabled, click the little pencil icon that shows, and click True.

You'll see a couple of lines added to your Workspace Settings, each starting with python.linting, as shown in Figure 3-2.