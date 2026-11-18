# 4.3 System Interface

Fig. 3(a) is the web page which user can fill in his information and select the spec of virtual machine, the operating system and software. After user clicks submit, the page will change to Fig. 3(b). When the system finishes deployment, the user will get an email, which contains the login information of the new virtual machine as shown in Fig. 3(c).

![](bbox=[0.2, 0.21, 0.82, 0.52])

Fig. 3. Web pages: (a) User interface (b) Show the information user input (c) Mail

# 5 Evaluation and Analysis

We use four different specs of virtual machine(VM) to test the software deployment time and VM deployment time: Spec1- CPU: 1 , RAM: 512MB, Storage: 40GB; Spec2- CPU: 2 , RAM: 512MB, Storage: 40GB; Spec3- CPU: 1 , RAM: 1024MB, Storage: 40GB; Spec4- CPU: 1 , RAM: 512MB, Storage: 80GB. The VM deployment time is the time which a virtual machine is turned on to running state. The software deployment time is that Puppet deploys software on it and measuring its time after the virtual machine is ready. We only evaluate the deployment time with Ubuntu 12.04, Ubuntu contains Java 1.7.0, MySQL and Tomcat7 for user to choice. In Fig 4 we can see the VM and software deployment time form spec 1 to spec 4.

In Table 1 we give a comparison to the Ubuntu VM with different cores. We can see that CPU cores won't affect software deployment time much.