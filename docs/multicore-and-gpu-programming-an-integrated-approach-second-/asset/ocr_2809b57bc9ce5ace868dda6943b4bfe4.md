line does just that, i.e., filter the output for lines containing ssh. These are in turn passed to the gawk utility for extracting their second column which contains the IP of the corresponding host.

The hosts can be subsequently verified, i.e., checking that the user credentials are appropriate for logging on, via the following line, which attempts to run an echo command in each of them:

```
$ for f in "cat hostsWithSSH"; do ssh $f echo $f; done
```

The above line should be attempted only after the SSH agent has started, as shown in Section B.1.

# B.2.2 Automatic generation of a hostfile

An MPI hostfile can potentially hold the number of processes each of the hosts can support. An obvious reason for doing this is to maximize the hosts' utilization, as the number of cores can be incorporated into MPI's deployment process.

The following script combines the steps explained in the previous section and the information available in the /proc pseudofilesystem of Linux to automatically generate an appropriate hostfile:

```
#!/bin/bash
# File : hostBuild.sh

uname="whoami"
tmpfile1=/tmp/hosts_${uname}
tmpfile2=/tmp/hosts2_${uname}
# Discover all the hosts matching the supplied IP pattern(s)
nmap -o6 ${tmpfile} $* >/dev/null
# Get the IP of the localhost. It has to participate in the launch
ifconfig | head -2 | tail -1 | gawk -F "addr:" '{print $2}' | \
gawk '{print $1}' > ${tmpfile2}
# Filter out the hosts not supporting SSH
grep ssh ${tmpfile} | gawk -F " " '{print $2}' >> ${tmpfile2}
# Remove -if it exists- a duplicate entry for localhost
uniq ${tmpfile2} ${tmpfile}
# Get the cores for each host in the temporary file
for h in 'cat ${tmpfile}'
do
res="ssh -o ConnectTimeout=5 -o BatchMode=yes -o \
StrictHostKeyChecking=no $h cat /proc/cpuinfo 2>/dev/null | \
grep processor | wc | gawk '{print $1}'"
# Output the IP only if there is a valid response from the previous command
```