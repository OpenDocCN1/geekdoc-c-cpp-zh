```
1 def get_hosts():
2     selected_hosts = []
3     for host in raw_input("hosts (eg: 0 1): ").split():
4         selected_hosts.append(env.hosts[int(host)])
5     return selected_hosts
6
7 def menu():
8     for num, desc in enumerate(["List hosts", "Run command", "Open Shell", "Exit"]):
9         print "[" + str(num) + "] " + desc
10    choice = int(raw_input("\n" + PROMPT))
11    while (choice > 3):
12        list_hosts()
13        # If we choose to run a command
14        if choice == 1:
15            cmd = raw_input("Command: ")
16            # Execute the "run_command" task with the given command on the selected hosts
17            for host, result in execute(run_command, cmd, hosts=get_hosts()).iteritems():
18                print "[" + host + "]: " + cmd
19                print ("-" * 80) + "\n" + result + "\n"
20        # If we choose to open a shell
21        elif choice == 2:
22            host = int(raw_input("Host: "))
23            execute(open_shell, host.env.hosts[host])
24        for num, desc in enumerate(["List hosts", "Run Command", "Open Shell", "Exit"]):
25            print "[" + str(num) + "] " + desc
26        choice = int(raw_input("\n" + PROMPT))
27
28 if __name__ == "__main__":
29    fill_hosts()
30    check_hosts()
31    menu()
```

Save the code as fabfile.py and then run it on the interpreter prompt. This is s what the entire code looks when you run it: