
![](img/7c7320dd48da670d4f4cad64e5051f36_358_0.png)

Figure 19.5 EDPNs of atomic system functions.

A subtle change is made in Table 19.4: the data place d2 is named “Country selected.” It is more precise to have a data place for each country, but this really complicates the subsequent drawings. As it stands, it still represents a workable implementation.

The next step in building an EDPN description of the currency conversion GUI is to develop the EDPNs for the individual atomic system functions. These are shown in Figure 19.5. As we saw in Chapter 14, system-level threads are built up by composing atomic system functions into sequences. One such thread is shown in Figure 19.6.

We are finally in a position to describe various sets of system-level test cases for the currency conversion GUI. The lowest level is to simply exercise every atomic system function. This is a little artificial, because many atomic system functions have data outputs that are not visible system-level outputs. Even worse, the possibility always exists that an atomic system function has no port outputs, as with s1: Store U.S. dollar amount. At the system testing level, we cannot tell if an amount is correctly stored, although we can look at the screen and see that the correct amount has been entered.

The next level of system testing is to exercise a suitable set of threads. This begs the question of what constitutes “suitable.” Here are some easy possibilities; exercise a set of threads that:

- Uses every atomic system function
- Uses every port input
- Uses every port output

Beyond this, we can look at a directed graph of atomic system functions, as shown in Figure 19.7. This is only a partial graph; it shows mainline behavior. The thread <s1, s2, s6, s7> (the one in Figure 19.6) is one of 16 paths. Half of these end with the Clear button clicked; the other half end with the Quit button. Consider the set T of threads (T1, T2, T3, T4) where their ASF sequences are listed next.

```
T1 = <s1, s4, s6, s7>
T2 = <s1, s2, s6, s7>
T3 = <s3, s1, s6, s8>
T4 = <s5, s1, s7, s8>
```

The threads in set T have the following "coverages":

- Every atomic system function
- Every port input
- Every port output

As such, set T constitutes a reasonable minimum level of system testing for the currency conversion GUI. We could go into more detail by exploring some next-level user behavior. The thread T5 = <s1, s2, s6, s3, s6, s4, s6, s5, s6, s7, s8> is a good example, where the user converts a U.S. dollar amount to each of the four currencies, then Clears the screen and Quits. We could also explore some of the many abnormal user behavior sequences (the sequences are abnormal, not the users!), such as T6 = <s1, s2, s3, s4, s5, s6, s7, s8>. In T6, the user changes his or her mind about which currency to convert. We could also look at almost silly threads, such as T7 = <s1, s2, s3, s2, s3, s2, s3, s2, s3, s8>, in which the user toggles between two countries and then quits.

Threads such as T7 can be infinitely long, thus, an infinite number of possible threads occur in this GUI. This is seen more abstractly in the incidence matrix that completes the partial graph in Figure 19.7:

| | s1 | s2 | s3 | s4 | s5 | s6 | s7 | s8 |
|---|---|---|---|---|---|---|---|---|
| s1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| s2 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 |
| s3 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| s4 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
| s5 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| s6 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| s7 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| s8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Exercises

1. If you look carefully at Figure 19.5, you will see that the atomic system function s8 (clicking on the Quit button) is missing. Make an EDPN for s8. What inputs do you need?

2. Part of the art of GUI design is to prevent user input errors. Event-driven applications are particularly vulnerable to input errors because events can occur in any order. As the given pseudocode definition stands, a user could enter a U.S. dollar amount and then click on the Compute button without selecting a country. Similarly, the user could select a country and then click on the Compute button without inputting a dollar amount. In an object-oriented application, we can control this by being careful about when we instantiate objects. Revise the GUI class pseudocode to prevent these two errors.

## Chapter 20

### Object-Oriented System Testing

System testing is (or should be) independent of system implementation. A system tester does not really need to know if the implementation is in procedural or object-oriented code. As we saw in Chapter 14, the primitives of system testing are port input and output events, and we know how to express system-level threads as event-driven Petri nets (EDPNs). The issue is how to identify threads to be used as test cases. In Chapter 14, we used the requirements specification models, particularly the behavioral models, as the basis of thread test case identification. We also discussed pseudostructural coverage metrics in terms of the underlying behavioral models. In a sense, this chapter is very object oriented: we inherit many ideas from system testing of traditional software. The only real difference in this chapter is that we presume the system has been defined and refined with the universal modeling language (UML). One emphasis, then, is finding system-level thread test cases from standard UML models.

### 20.1 Currency Converter UML Description

We will use the currency converter application as an example for system testing. Because the universal modeling language from the Object Management Group is now widely accepted, we will use a rather complete UML description, in the style of Larman (1998). The terminology and UML content generally follow the Larman UML style, with the addition of pre- and postconditions in expanded essential use cases.

#### 20.1.1 Problem Statement

The currency converter application converts U.S. dollars to any of four currencies: Brazilian real, Canadian dollars, European Union euros, and Japanese yen. The user can revise inputs and perform repeated currency conversion.

| Reference No. | Function | Category |
|---|---|---|
| R1 | Start application | Evident |
| R2 | End application | Evident |
| R3 | Input U.S. dollar amount | Evident |
| R4 | Select country | Evident |
| R5 | Perform conversion calculation | Evident |
| R6 | Clear user inputs and program outputs | Evident |
| R7 | Maintain exclusive-or relationship among countries | Hidden |
| R8 | Display country flag images | Frill |

#### 20.1.2 System Functions

In the first step, sometimes called project inception, the customer/user describes the application in very general terms. This might take the form of “user stories,” which are precursors to use cases. From these, three types of system functions are identified: evident, hidden, and frill. Evident functions are the obvious ones. Hidden functions might not be discovered immediately, and frills are the “bells and whistles” that so often occur. Table 20.1 lists the system functions for the currency converter application.

#### 20.1.3 Presentation Layer

Pictures are still worth a thousand words. The third step in Larman’s approach is to sketch the user interface; our version is in Figure 20.1. This much information can support a customer walk-through to demonstrate that the system functions identified can be supported by the interface.

![](img/7c7320dd48da670d4f4cad64e5051f36_363_0.png)

Figure 20.1 User interface sketch.

#### 20.1.4 High-Level Use Cases

The use case development begins with a very high-level view. Notice, as the succeeding levels of use cases are elaborated, much of the early information is retained. It is convenient to have a short, structured naming convention for the various levels of use cases. Here, for example, HLUC refers to high-level use case (where would we be without acronyms?). Very few details are provided in a high-level use case; they are insufficient for test case identification. The main point of high-level use cases is that they capture a narrative description of something that happens in the system to be built.

| HLUC 1 | Start application |
|---|---|
| Actor(s) | User |
| Type | Primary |
| Description | The user starts the currency conversion application in Windows® |

| HLUC 2 | End application |
|---|---|
| Actor(s) | User |
| Type | Primary |
| Description | The user ends the currency conversion application in Windows® |

| HLUC 3 | Convert dollars |
|---|---|
| Actor(s) | User |
| Type | Primary |
| Description | The user inputs a U.S. dollar amount and selects a country; the application computes and displays the equivalent in the currency of the selected country |

| HLUC 4 | Revise inputs |
|---|---|
| Actor(s) | User |
| Type | Secondary |
| Description | The user resets inputs to begin a new transaction |

#### 20.1.5 Essential Use Cases

Essential use cases add “actor” and “system” events to a high-level use case. Actors in UML are sources of system-level inputs (i.e., port input events). Actors can be people, devices, adjacent systems, or abstractions such as time. The numbering of actor actions and system responses (port output events) show their approximate
