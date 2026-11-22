# Page Controller **

When developing a Model-View-Controller (188) architecture where the view is remote from the model ...

... we may need a mechanism to consolidate the handling and execution of service requests issued by a specific form in a form-based user interface.

Some applications offer form-based user interfaces, with each form invoking a coherent, interrelated set of application functions. Encapsulating the handling of each type of client request in a separate controller, however, could complicate controller implementations and duplicate functionality that is common to handling the requests issued from a specific form.

For example, in Web applications with static HTML pages, some pages handle the input and processing of specific data records by taking the input, loading data from the database if the record already exists, and checking the integrity of the record's data before processing it in the application. Similarly, results of data processing may be displayed to users. There could also be common constraints on the execution of specific functions, such as security, logging, and other housekeeping functionality. A strict encapsulation of each type of function offered by a page into a separate controller, however, would ignore their interdependencies and common execution constraints, yielding complicated and redundant code that is hard to maintain and evolve.

Therefore:

For each form offered by an application's user interface, introduce a page controller to control the execution of all requests issued from that form.

![](bbox=[0.15, 0.75, 0.88, 0.89])