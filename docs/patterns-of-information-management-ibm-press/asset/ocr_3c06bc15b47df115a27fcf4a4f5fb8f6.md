+   • The information is only required for a short period of time and an implementation that does not impact the existing information node is required.

# Example

One of MCHS Trading's managers needs to create documents and presentation to support his or her role. He or she needs somewhere to store them with the related information that is supporting his or her work.

# Forces

+   • Ownerless information—Information that does not have an owner is rarely managed properly.

+   • Shared information needs broader availability—Information nodes may be available at different times of the day. An information node must be available whenever any of the information processes (local or remote) need it.

# Solution

Design a file/directory structure or database schema to act as a store for the information. Information processes running in different information nodes are responsible for consuming and maintaining this information.

The information store is a very flexible and simple information node that is not able to run information processes beyond those needed to manage the information node itself. Its schematic is shown in Figure 5.40.

![](bbox=[0.05, 0.62, 0.76, 0.9])

Figure 5.40 Schematic of an information store.