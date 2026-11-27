For example, consider the requirement “Add New Client,” which can be transcribed as follows:

The manager selects “add new client” from the system menu. The system displays a blank client form. The manager enters the social security number of the new client. The system retrieves the client list and checks that the client does not exist. The manager enters the required client information fields: name, date of birth, postal address and credit card number. The manager selects “save changes”. The system updates the client information. [8]

```
The system displays a blank client form.
NP: the system
VP: displays a blank client form
→ Candidate responsibility: display blank client form
The manager enters the social security number of the new client.
NP: the manager
VP: enters the social security number of the new client
→Candidate responsibility: user input (“social security number of the new client”)
...
```

Fig. 2. Grouping of identified responsibilities (partial, from [8]).

Accordingly, from the sentence The manager selects “add new client” from the system menu, we can extract: Noun: the manager, identified as the actor of this requirement Verb: selects “add new client” from the system menu, where the verb is considered an external input to the system.

Consequently, the responsibility of the system would be to wait for user input, i.e., from the manager.

Such a mining process is followed by grouping of the identified responsibilities, e.g., a cluster, as shown in Figure 2. A complete description of the method is detailed in [8].

Suppose that we model this “add new client” scenario using FM. Can the FM diagram accomplish the same aim of identifying potential software responsibilities and components of the system to be developed? Figure 3 shows such a representation.

The manager generates (1) a request for the menu of tasks that flows to the system (2), where it is processed (3). This triggers (4) creating such a menu (5) that flows to the manager (6). The manager processes (7 – e.g., browses the menu and triggers the creation (8) of a selection (“Add New Client”) that flows to the system (9). The system processes the selection and sends the blank form to the manager (10). The manager enters the social security number of the new client, which flows to the system (11).

![](bbox=[0.19, 0.51, 0.88, 0.85])

Fig. 3. FM representation of “add new client”