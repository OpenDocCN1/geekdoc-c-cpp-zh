```
```text
$ python -V
Python 2.7.9
```
```

# ### 1.1.5 Editors

Choosing an editor can be very crucial for the successful development of your scripts. You have to be completely comfortable with your editor and have full knowledge of how it writes files. For instance, scripts written on Microsoft Windows™ Notepad can have several issues when you port the files to a Linux or BSD operating system. Those files might have carriage return issues Control-M (^M) on each statement. You would have to manually remove them on each statement or do a file wide search and replace which can be tricky because you need an escape code to find it. The escape code is (0xD) or (\x0D). However you can avoid these issues by using a compatible editor.

# ### 1.1.6 Case Sensitive

You might have noticed Microsoft Windows™ is not case sensitive. However, on a Unix variant operating system or Linux, you will need to be more specific when executing scripts. For example, typing “python” at the command prompt would list the following:

Note: To exit out of the interpreter press "Ctrl-D" followed by enter or type “exit()”.

```
```text
$ python
Python 2.7.6 (default, Mar 22 2014, 22:59:56)
[GCC 4.8.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>>
```
```

Uppercase Python would reveal an error as follows:

```
```text
$ Python -bash: Python: command not found
```
```

If you are using python in iOS, Apple accepts the uppercase “Python”, and you will not see an error.

# ### 1.1.7 Additional Packages

You will learn how to download the following packages in later chapters as you need them: