![](bbox=[0.15, 0.08, 0.85, 0.3])

# FIGURE 11.1: Collaborative anonymization for vertically partitioned data

tributes. Say, publisher 1 owns {RecID, Job, Sex, Age} and publisher 2 owns {RecID, Salary, Disease}, where RecID, such as the SSN, is the record identifier shared by all data holders. They want to publish an integrated k-anonymous table on all attributes. Also, no data holder should learn more specific information, owned by the other data holders, than the information appears in the final integrated table.

In Chapter 11.2, we study the problem of collaborative anonymization for vertically partitioned data in the context of a data mashup application and use a real-life scenario to motivate the information and privacy requirements as well as the solution. In Chapter 11.3, we study the cryptographic approaches to the collaborative anonymization problem.

# 11.2 Privacy-Preserving Data Mashup

The problem of collaborative anonymization for vertically partitioned data has been applied to the scenario of a distributed data mashup application [172]. In this Chapter 11.2, we use this real-life data mashup application to illustrate the problem and the solution.

Mashup is a web technology that combines information and services from more than one source into a single web application. It was first discussed in a 2005 issue of Business Week [117] on the topic of integrating real estate information into Google Maps. Since then, web giants like Amazon, Yahoo!, and Google have been actively developing mashup applications. Mashup has created a new horizon for service providers to integrate their data and expertise to deliver highly customizable services to their customers.

Data mashup is a special type of mashup application that aims at integrating data from multiple data holders depending on the user's service request.