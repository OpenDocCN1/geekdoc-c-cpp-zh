Programs that start from the command line receive the command line arguments in the argv list defined in the sys module.

Your program receives its command line arguments in the argv list defined in the sys module. In our example, the argv list has a length of 3 and contains the strings

```
argv[0]: "program.py"
argv[1]: "-v"
argv[2]: "input.dat"
```

Let us write a program that *encrypts* a file—that is, scrambles it so that it is unreadable except to those who know the decryption method. Ignoring 2,000 years of progress in the field of encryption, we will use a method familiar to Julius Caesar, replacing A with a B, D with an E, and so on (see Figure 1). Note that a Caesar cipher only modifies the upper- and lowercase letters. Spacing and punctuation marks are left unchanged.

![](bbox=[0.725, 0.185, 0.895, 0.375])

The emperor Julius Caesar used a simple scheme to encrypt messages

The program takes the following command line arguments:

+   - An optional -d flag to indicate decryption instead of encryption
+   - The input file name
+   - The output file name

For example,

```
python cipher.py input.txt encrypt.txt
encrypts the file input.txt and places the result into encrypt.txt.
python cipher.py -d encrypt.txt output.txt
decrypts the file encrypt.txt and places the result into output.txt.
```

![](bbox=[0.335, 0.605, 0.795, 0.665])

Figure 1 Caesar Cipher

```
ch07/cipher.py

##
# This program encrypts a file using the Caesar cipher.
#
from sys import argv

DEFAULT_KEY = 3

def main():
    key = DEFAULT_KEY
    inFile = ""
    outFile = ""
    files = 0 # Number of command line arguments that are files.
```