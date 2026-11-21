# 2.3.1.1 Characteristics of Virtualized Environments

Virtualization can create the artificial view that many computers are a single computing resource or that a single machine is really many individual computers. It can make a single large storage resource appear to be many smaller ones or make many smaller storage devices appear to be a single device. The three major components of virtualized environment are guest, host, and virtualization layer. The original environment is represented by the host where the guest is supposed to be managed. The guest represents the system component that interacts with the virtualization layer rather than with the host. The virtualization layer is responsible for recreating the same or a different environment where the guest will operate. The common characteristic of all these different implementations is that the virtual environment is created by means of a software program. Our present technologies allow profitable use of virtualization, and such advantages have always been characteristics of virtualized solutions.

# 2.3.1.2 Taxonomy of Virtualization Techniques

A taxonomy model provides an overview of the different types of virtualization technologies. The taxonomy model illustrates the main virtualization domains and their relation. Each domain is further divided into subtypes.

+   - Machine reference model: Virtualization methodologies substitute one of the layers and intercept the calls directed toward it. Hence, a clear separation between the layers simplifies their implementation, only requiring emulation of the interfaces and proper interaction with the underlying layer.

+   - Execution virtualization: Implementation of execution virtualization takes place on the top of the hardware by the OS, application, or libraries linked to an application image dynamically or statically. This type of virtualization includes the methods with an objective to imitate an execution environment separate from the one that hosts the virtualization layer.

+   - Hardware-level virtualization: The virtualization of computers or OSs, computer hardware virtualization hides the physical characteristics of a computing platform from users, instead showing another abstract computing platform. Hardware-level virtualization gives an abstract execution environment by means of computer hardware on top of which a guest OS can run. In this model, the host is represented by the physical computer hardware, the guest by the OS, the virtual machine by its emulation, and the virtual machine manager (VMM) by the hypervisor. Hardware-assisted virtualization means a situation in which the hardware gives an architectural support to build a VMM, which can run a guest OS in complete isolation. The hardware virtualization techniques are described as follows:

+   - Full virtualization: This method virtualizes the main physical server entirely to support applications and software to operate on virtualized divisions in a similar pattern. Full virtualization supports the unmodified guest OSs where unmodified denotes OS kernels that have not been modified to run on a hypervisor and, therefore, still execute privileged operations. Full virtualization has the following advantages:

+   - The existing system is combined with the newer one along with efficiency and well-organized hardware.

+   - The overall performance of a company is augmented, and the need for physical space is reduced by this technique.