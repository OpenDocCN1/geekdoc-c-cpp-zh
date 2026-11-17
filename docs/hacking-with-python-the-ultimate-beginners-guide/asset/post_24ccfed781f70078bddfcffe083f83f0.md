
nmap results by downloading the python-nmap package.

Tip: If you want to establish your development environment faster, you may want to get a copy of the BackTrack Linux Penetration Distribution, which essentially allows you to get access to tools that are used for forensics, network analysis, penetration testing, and wireless attacks.

## Your First Python Program: A Password Cracker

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
password file contains. Afterwards, it will then split the lines into the hashed password and its corresponding username. After that, the main function will call the testPass function to test the hashed passwords against the dictionary.

The testPass function will take the password that is still encrypted as a parameter and then will return after exhausting the words available in the dictionary or when it has successfully decrypted the password. This is how the program will look like:

```
import crypt
def testPass(cryptPass):
    salt = cryptPass[0:2]

    dictfile = open("dictionary.txt","r")
    for word in dictfile.readlines():
        word = word.strip("\n")
        cryptword = crypt.crypt(word,salt)
        if (cryptword == cryptPass):
            print "[+] Found Password: "+word+"\n"
            return
    print "[-] Password Not Found.\n"
    return

def main():
    passfile = open("passwords.txt")
    for Line in passfile.readlines():
        if "*" in line:
            user = line.split(":")[0]
            cryptPass = line.split(":")[1][1:].strip(" ")
            print "[*] Cracking Password For: "+user
            testPass(cryptPass)

if __name__ == "__main__":
    main()
```

When you run this code, you will be able to see this output:

```
programmer$ python crack.py
[*] Cracking Password For: victim
[+] Found Password: egg
[*] Cracking Password For: root
[-] Password Not Found.
```

Judging from these results, you will be able to deduce that the password for the username ‘victim’ is right in the dictionary that you have available. However, the password for the username ‘root’ is a word that your dictionary does not contain. This means that the administrator’s password in the system that you are trying to exploit is more sophisticated, but can possibly be contained in another dictionary type.

At this point, you are now able to set up an ideal hacking environment for Python and learn how to make use of available resources from other hackers. Now that you are able to create your first hacking tool, it’s time for you to discover how you can make your own hacking scripts!

## Chapter 8: Network Hacking

A network attack is any process or tactic that will allow a hacker to compromise a network's security. When you are able to perform a network attack, you can use a user's account and the privileges that are attached to it, steal or modify stored data, run a code to corrupt a system or data, or prevent an authorized user from accessing a service.

In this chapter, you will learn how to attack a network using some third-party tools and codes that you can write using Python. At the same time, you will also gain better awareness on how hackers gain information about their target and perform attacks based on the vulnerabilities that they were able to discover.

### Reconnaissance: The Opening Salvo to Your Attack

Hacking a system begins with reconnaissance, which is the discovery of strategic vulnerabilities in network before launching any cyber-attack. You can think of this as a hacker’s research about their targets – the more information they know about the network that they want to hack, the more ideas they can gather about the best tools that they can use in order to launch attacks that are most likely to become undetected by the targeted user while causing the most damage possible.

Take note that everyone can be a hacker’s target, which means that learning how hackers perform reconnaissance means being able to protect your own system as well. Whenever you connect to the internet and send data over the web, you are leaving behind footprints that hackers can trace back to you. When that happens, it is possible that hackers will want to study your activities over your network and discover vulnerabilities in your system that will make it easier for them to infiltrate and steal data that can be of value to them.

In this section, you will learn how to build simple scripts that will allow you to scan your target’s vulnerable TCP ports. In order to interact with this open ports, you will also need to create TCP sockets.

Python is one of the modern programming languages that allows you to gain access to BSD socket interfaces. If you are new to this concept, BSD sockets give you an interface that will allow you to write applications so that you can do communications with a network right in between hosts. By doing a series of socket API utilities, you will be able to connect, listen, create, bind, or send traffic on a target’s TCP/IP sockets.

What happens when you are able to exploit a target’s TCP? If you are able to know the IP address and the TCP ports that are associated with the service that you want to target, then you can better plan your attack. Most of the time, this information is available to system administrators in an organization and this data is also something that admins need to hide from any attacker. Before you can launch any attack on any network, you will need to gain this information first.

### Making Your Port Scanner

Port scanning is a method in which you can assess which of the ports in a targeted computer is open, and what kind of service is running on that specific port. Since computers are operating to communicate with other devices and perform a function by opening a port to send and receive data, open ports can be a vulnerability that hackers will want to exploit. Think of an open port to be similar to an open window to a burglar – these open ports serve as a free passage to any hacker that will want to steal data or set up shop inside a computer to exploit its weaknesses for an extended amount of time.

Take note that port scanning is not an illegal activity to do – in fact, network security personnel scan the ports of client computers in order to learn about their vulnerabilities and apply the security protocol needed. However, port scanning is also the best way for any hacker to discover new victims and find out the best way to hack their system. At the same time, repetitive port scans can also cause a denial of service, which means that a legitimate user may not be able to use a
