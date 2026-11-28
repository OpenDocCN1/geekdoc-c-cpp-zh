agement, the various user interfaces, and perhaps also the communications and database components.

Snett believes strongly that projects live or die by having one person with a clear vision, so he asks that you do the initial architectural analysis and design before hiring any programmers. You set out to analyze the problem.

# Divide and Conquer

It quickly becomes obvious that you really have more than one problem to solve. You divide the project into these significant subprojects:

+   - **Communications**: The capability for the software to dial into the email provider via modem, or to connect over a network.
+   - **Database**: The capability to store data and to retrieve it from disk.
+   - **Email**: The capability to read various email formats and to write new messages to each system.
+   - **Editing**: Providing state-of-the-art editors for the creation and manipulation of messages.
+   - **Platform issues**: The various UI issues presented by each platform.
+   - **Extensibility**: Planning for growth and enhancements.
+   - **Organization and scheduling**: Managing the various developers and their code interdependencies. Each group must devise and publish schedules, and then be able to plan accordingly. Senior management and marketing need to know when the project will be ready.

You decide to hire a manager to handle one of these items, organization and scheduling. You then hire senior developers to help you analyze and design, and then to manage the implementation of the remaining areas. These senior developers will create the following teams:

+   - **Communications**: Responsible for both dial-up and network communications. They deal with packets, streams, and bits rather than with email messages per se.
+   - **Message format**: Responsible for converting messages from each email provider to a canonical form (PostMaster standard), and back. It is also this team's job to write these messages to disk and to get them back off the disk as needed.
+   - **Message Editors**: This group is responsible for the entire UI of the product, on each platform. It is the editors' job to ensure that the interface between the