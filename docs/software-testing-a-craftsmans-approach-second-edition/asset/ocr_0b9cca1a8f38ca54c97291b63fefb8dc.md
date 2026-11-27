a port input event, traverses some programmed logic, and terminates in one of several possible responses (port output events)). As we saw in Chapter 13, PIN Entry entails a sequence of system-level inputs and outputs.

+   1. A screen requesting PIN digits
+   2. An interleaved sequence of digit keystrokes and screen responses
+   3. The possibility of cancellation by the customer before the full PIN is entered
+   4. A system disposition: A customer has three chances to enter the correct PIN. Once a correct PIN has been entered, the user sees a screen requesting the transaction type; otherwise, a screen advises the customer that the ATM card will not be returned, and no access to ATM functions is provided.

This is clearly in the domain of system-level testing, and several stimulus/response pairs are evident. Other examples of ASFs include Card Entry, Transaction Selection, Provision of Transaction Details, Transaction Reporting, and Session Termination. Each of these is maximal in an integration testing sense and minimal in a system testing sense. That is, we would not want to integration test something larger than an ASF; at the same time, we would not want to system test anything smaller.

The third candidate, the simple transaction, has a sense of “end-to-end” completion. A customer could never execute PIN Entry alone (a Card Entry is needed), but the simple transaction is commonly executed. This is a good example of a system-level thread; note that it involves the interaction of several ASFs.

The last possibility (the session) is actually a sequence of threads. This is also properly a part of system testing; at this level, we are interested in the interactions among threads. Unfortunately, most system testing efforts never reach the level of thread interaction. (More on this in Chapter 15.)

# 14.1.2 Thread Definitions

We simplify our discussion by defining a new term that helps us get to our desired goal.

# Definition

An atomic system function (ASF) is an action that is observable at the system level in terms of port input and output events.

In an event-driven system, ASFs are separated by points of event quiescence; these occur when a system is (nearly) idle, waiting for a port input event to trigger further processing. Event quiescence has an interesting Petri net insight. In a traditional Petri net, deadlock occurs when no transition is enabled. In an event-driven Petri net, event quiescence is similar to deadlock: but an input event can bring new life to the net. The SATM system exhibits event quiescence in several places: one is the tight loop at the beginning of SATM Main, where the system has displayed the welcome screen and is waiting for a card to be entered into the card slot. Event quiescence is a system-level property; there is an analog at the integration level — message quiescence.