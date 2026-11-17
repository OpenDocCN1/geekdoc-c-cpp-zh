# Creating an SSH Botnet

Now that you know how to create a port scanner and you are aware of how you can find vulnerable targets, you can now proceed to exploit their vulnerabilities. One of the ways to do this is to exploit the Secure Shell protocol (SSH) in order to get login credentials from clients.

What is a botnet? Bots, as the name implies, are incredibly useful when it comes to automating services in practically any device. Botnets, on the other hand, is a group of bots that are joined together by a network which allows system administrators e to efficiently do automated tasks over an entire system of users that are connected together by a server or a local network. While botnets are essentially tools for easy managing of several computers, they can also be tools that you can use for unintended purposes, such as creating a DoS or DDoS (Distributed Denial of Service) that may cause a website to load multiple times in a session or for commenting on social media sites continuously.

Here is a program that will allow you to create your own botnet using another popular Python library called Fabric, which will enable you to create an application called C&C (command and control) that will allow you to manage multiple infected hosts over a secure shell host.

# Creating the C&C

Assuming that you, as the attacker, already managed to compromise the SSH and already have access to them. Assuming that the hosts credentials are stored in a file that has this format: username@hostname:port password.

Now that you have these credentials, you will need to consider the functions that you need to create. This may mean that you need to run a status check to see running hosts, make an interactive shell session to communicate with a targeted host, and perform a command on selected hosts.

To begin, you will need to import every member of the namespace fabric.api:

```
from fabric.api import *
```

After that, you will need to have the environment variables, env.passwords (maps the host strings and the passwords that you can use) and env.hosts (manages the hosts’ master list), to be able to manage all the hosts that you want to target. Once you have these setup, you will not have to enter each password for each new connection.

```
for line in open('creds.txt','r').readlines():
    host, passw = line.split()
    env.hosts.append(host)
    env.passwords[host] = passw
```

Now that you have this setup, you can now proceed to running the commands. Here are the functions that you can use to can use:

+   - local(command) – runs a command on the targeted local system
+   - sudo(command) – performs a shell command remotely using superuser (or admin) privileges