# Your First Python Program: A Password Cracker

Python's strength lies in the robust libraries that you can use when creating your own programs.
This Python program will not only teach you how you can crack passwords, but also help you
learn how to embed a library in your code and get results that you want.

To write this password cracker, you will need to have a crypt() algorithm that will allow you to
hash passwords that are in the UNIX format. When you launch the Python interpreter, you will
actually see that the crypt library that you need for this code is already right in the standard
library. Now, to compute for an encrypted hash of a UNIX password, all you need to do is to call
the function crypt.crypt() and then set password and salt as parameters. The code should return
with a string that contains the hashed password.

Here is how it should be done:

```
Programmer$ python
>>> help('crypt')
Help on module crypt:
NAME
crypt
FILE
/System/Library/Frameworks/Python.framework/Versions/2.7/lib/
python2.7/lib-dynload/crypt.so
MODULE DOCS
http://docs.python.org/library/crypt
FUNCTIONS
crypt(...)
crypt(word, salt) -> string
word will usually be a user's password. salt is a 2-character string
which will be used to select one of 4096 variations of DES. The
characters in salt must be either '.', '/', or an alphanumeric
character. Returns the hashed password as a string, which will be
composed of characters from the same alphabet as the salt.
```

Now, you can try hashing a target's password with the function crypt(). Once you are able to
import the necessary library, you can now send the parameters salt "HX" and the password "egg"
to the function. When you run the code, you will get a hashed password that contains the string
"HX9LLTdc/jjIDE". This is how the output should look like:

```
programmer$ python
>>> import crypt
>>> crypt.crypt("egg", "HX")
'HX9LLTdc/jjIDE'
```

When that happens, you can simply write a program that uses iteration throughout an entire
dictionary, which will try against each word that will be possibly yield the word used for the
password.

Now, you will need to create two functions that you can use in the program that you are going to
write, which are testPass and main. The main function will pull up the file that contains the
encrypted password, which is password.txt, and will then read all the contents in the lines that the
password file contains. Afterwards, it will then split the lines into the hashed password and its