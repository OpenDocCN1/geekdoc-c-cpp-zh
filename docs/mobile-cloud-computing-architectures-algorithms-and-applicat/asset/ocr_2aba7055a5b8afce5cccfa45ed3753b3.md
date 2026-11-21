# 5.5 Green Mobile Cloud Computing

Efforts to reduce energy consumption are achievable by decreasing the energy consumption from the conventional sources to offer both economic and ecological benefits [2,24]. Intuitively, major benefits include cost reduction, energy conservation, and environment protection.

# 5.5.1 Energy Saving in Mobile Cloud Infrastructures

A large portion of the energy consumed in MCC is wasted because of idle cloud servers. Rahman et al. [24] and Li et al. [25] discuss an energy conservation architecture for mobile cloud, which takes into consideration efficient placement of applications on the cloud servers. Inefficient placement and migration of application may result in allocations of server machines that consume comparatively high energy. The architecture proposed by Rahman et al. [24] uses an energy-aware algorithm to create application placement and scheduling schemes in response to the workload arrival, departure, and resizing events. The strategy introduced in Li et al. [25] recognizes two types of servers:

+   - Open Box: represents an active server
+   - Close Box: represents an idle server

This method addresses the following issues:

+   1. Rate of workload arrival: Newly arrived workload replaces existing ones.
+   2. Rate of workload departure: Released resource by a departing workload is rearranged to reduce the number of running nodes.
+   3. Rate of workload resizing: The rate involves either of the following:
+      a. Workload inflation: This occurs when the number of applications or workload increases. It affects the performance of other workloads.
+      b. Workload deflation: This occurs when the number of workloads decreases. As a result some resources are released, which causes idling of resources and energy usage.

In this architecture, workloads are coupled tightly to minimize the number of active servers, that is, open boxes. Proper mapping of resources with workload arrival, departure, or resizing is necessary to prevent wastage of resources and energy. The scheme has two primary aims [25]:

+   1. Reduction of the number of active servers that is open boxes
+   2. Reduction of the number of migrations.

Energy-saving architecture of MCC consists of several functional components [25] as shown in Figure 5.17:

+   - Global controller
+   - VM controller