disruption. This is analogous to a problem solved long ago for computer hardware in which failed disks and processors can be swapped out and replaced with properly operating units, without requiring the overall hardware to stop operating. Large servers can be thought of as consisting of multiple “blade servers,” which are essentially integrated disk-processor combinations that can be removed or inserted without requiring shutdown and reboot. In the hardware industry, this is called a hot swap.

Here are some reasons why there are potential problems during the integration process for SaaS systems.

+   1. The SaaS system may have been implemented as a single entity, which has a specific combination of hardware, software, and underlying operating system. There may be many replicated versions of this single entity that are hidden within the cloud and, therefore, are not easily visible to individual users on their web browsers. This can lead to inconsistencies if there are so many replicated versions that changing all of their services takes too long a time. This is only a problem for SaaS systems of very large scale.

+   2. If one or more changed components of the entities making up the SaaS system is very large, such as a back-end database, the time for integration may take too long from the perspective of many users.

+   3. The SaaS system may reside largely inside of a company’s firewall. If the software that uses the service uses a combination of software operating inside the cloud and specialized software interacting with a user’s browser, there may be issues due to browser security policies or configuration settings.

+   4. There may be security problems if multiple applications from different organizations are running on the same cloud server. Many large-scale consumer and healthcare data applications require the use of dedicated hosting clouds such as those offered by Terremark (a subsidiary of Verizon) to avoid this problem.

# 6.11 MANAGING CHANGE IN THE INTEGRATION PROCESS

We will now consider some issues that occur in software integration, regardless of the approach taken. When a particular software module is changed because of a problem that occurs during system integration, it is necessary to make sure that no new defects are introduced into the system at the same time that another module is fixed. The interactions between software modules are often quite complex and changes frequently occur. A basic problem that we must address is how to incorporate change into the software integration process.

The change problem can be classified as falling into one of two categories. If the problem occurred because a particular software module was changed, we need to only consider those modules that may be affected by the change. The bottom-up and top-down approaches to software system integration limit the effect of changes to modules that have already been integrated. Thus, only modules at a lower level than the faulty module must be