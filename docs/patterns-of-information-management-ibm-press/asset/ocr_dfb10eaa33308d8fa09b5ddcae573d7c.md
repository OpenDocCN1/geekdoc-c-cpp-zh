# Consequences

# Benefits:

+   - Understanding and managing the important events that occur in an organization helps it plan for how it should react when certain events happen.

# Liabilities:

+   - Events are happening all of the time. It is important to focus on those that are significant to the organization.

# Example Resolved

The customer service representative creates a customer address change event information element. This causes the new customer address information process to run, which looks up the customer in the Customer Hub to discover the list of accounts that the customer has. It then updates the address first in the Customer Hub, and then in any other system that holds the customer details.

# Known Uses

Information events are sometimes referred to as notifications. They are often saved to an audit log as a record of what is happening.

The Common Base Event standard provides a comprehensive view of the type of information that should be included in an information event: http://www.eclipse.org/tptp/platform/documents/resources/cbe101spec/CommonBaseEvent_SituationData_V1.0.1.pdf

# Related Patterns

Information events typically act as INFORMATION TRIGGERS to start an appropriate INFORMATION PROCESS to react to the event.

The STATE DRIVEN PROCESS is an information process that is driven by information events.

The INFORMATION EVENT STORE provides managed storage for events.

# Information Processing Variables

![](bbox=[0.53, 0.79, 0.61, 0.84])

# Context

The way an information element is managed depends on what it represents and how it is used.

# Problem

An information process operates in a context that defines why it was started and the existing information elements that it should be working with.

It needs easy access to the information for every step of its processing.