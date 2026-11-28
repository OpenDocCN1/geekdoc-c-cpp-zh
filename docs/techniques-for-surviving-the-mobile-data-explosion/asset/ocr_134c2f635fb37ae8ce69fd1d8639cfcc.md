![](bbox=[0.25, 0.1, 0.75, 0.275])

# FIGURE 13.1 Auxiliary device approach for security.

![](bbox=[0.3, 0.34, 0.7, 0.53])

# FIGURE 13.2 Hypervisor approach for security.

a compromised hypervisor, there is no way for a malware on the personal virtual phone to get sensitive data that is only available in the unencrypted format on the business virtual phone. A hypervisor-based solution will work well in most commercial contexts. The only challenge is that some of the mobile phone makers may not support a hypervisor on their devices.

A variation on the theme of the hypervisor will be for the operating system to offer two different containers for applications to run in, one container for enterprise applications and one container for personal applications. An appropriately enhanced operating system can support separation between two categories of applications and allow two virtual devices on a single physical hardware. However, at the time of writing this book, none of the leading operating systems for mobile phone were offering such a system.

The third approach will be to have special enterprise applications that keep any sensitive information stored in the device in an encrypted format. The information is accessed by a password which is only known to the authorized user. A malware will need to intercept the visual display or the keyboard in order to intercept the password or the unencrypted sensitive information.