# Known Uses

Any information node (server) will have commands and menu options to start and stop its server and to configure it with settings. The information node management process implements these commands and property sheets.

# Related Patterns

An information node management process is present in each INFORMATION NODE and is operated by an INFRASTRUCTURE OPERATOR. It is started with a MANUAL INFORMATION TRIGGER.

# Scheduling Process

![](bbox=[0.36, 0.34, 0.44, 0.38])

# Context

An organization requires an information process to support one of its activities.

# Problem

*Information processes need to run at regular time intervals.*

# Example

MCHS Trading generated invoices based on received orders. This created inefficiencies and customer dissatisfaction as canceled orders, insufficient inventory to complete shipments, and other events required generation of offsetting or credit invoices.

# Forces

+   - The real world impacts the business's activities—The activities of a business are often complicated by the inconsistencies in the organization and the world beyond.
+   - An activity may involve contributions from multiple processes.
+   - An activity may involve complex or specialized processing.
+   - An activity takes time (minutes, days, weeks, or years)—Any IT infrastructure supporting the activity may fail.

# Solution

Create an information process that can trigger other processes according to a schedule.

This information process makes use of the operating system services to regularly check the time and trigger information processes at the time that has been specified in its configuration.