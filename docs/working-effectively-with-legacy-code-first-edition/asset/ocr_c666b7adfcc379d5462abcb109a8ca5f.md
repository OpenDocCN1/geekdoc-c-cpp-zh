Let's look at an example. Figure 7.1 shows a small set of collaborating classes, all in the same package.

![](bbox=[0.12, 0.18, 0.76, 0.35])

Figure 7.1 Opportunity handling classes.

We want to make some changes to the AddOpportunityFormHandler class, but it would be nice if we could make our build faster, too. The first step is to try to instantiate an AddOpportunityFormHandler. Unfortunately, all of the classes it depends upon are concrete. AddOpportunityFormHandler needs a ConsultantSchedulerDB and an AddOpportunityXMLGenerator. It could very well be the case that both of those classes depend on other classes that aren't in the diagram.

If we attempt to instantiate an AddOpportunityFormHandler, who knows how many classes we'll end up using? We can get past this by starting to break dependencies. The first dependency we encounter is ConsultantSchedulerDB. We need to create one to pass to the AddOpportunityFormHandler constructor. It would be awkward to use that class because it connects to the database, and we don't want to do that during testing. However, we could use Extract Implementer (356) and break the dependency as shown in Figure 7.2.