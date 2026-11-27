
### 14.7.3 Progression vs. Regression Testing

When we discussed software development life cycles in Chapter 12, we mentioned that the use of builds induces the need for regression testing. When build 2 is added to build 1, we test the new material in build 2, and we also retest build 1 to see that the new material has no deleterious effect on build 1 contents. (The industrial average for such “ripple effect” is that 20% of changes to an existing system induce new faults in the system.) If a project has several builds, regression testing implies a significant repetition of testing, especially for the early builds. We can reduce this by concentrating on the difference between progression and regression testing.

The most common approach to regression testing is to simply repeat the system tests. We can refine this (and drastically reduce the effort) by choosing test threads with respect to the goals of regression and progression testing. With progression testing, we are testing new territory, so we expect a higher failure rate than with regression testing. Another difference is that because we expect to find more faults with progression testing, we need to be able to locate the faults. This requires test cases with a diagnostic capability — that is, tests that can fail only in a few ways. For thread-based testing, progression testing should use shorter threads that can fail only in a few ways. These threads might be ordered as we did with the SATM thread test set, such that longer threads are built up from shorter (and previously tested) threads.

We have lower expectations of failure with regression testing, and we are less concerned with fault isolation. Taken together, this means regression testing should use longer threads, ones that can fail in several ways. If we think in terms of coverage, both progression and regression testing will have thorough coverage, but the density is different. State and transition coverage matrices (like Tables 14.8 and 14.9) will be sparse for progression testing threads and dense for regression testing threads. This is somewhat antithetical to the use of operational profiles. As a rule, “good” regression testing threads will have low operational frequencies, and progression testing threads will have high operational frequencies.

### References

- Topper, Andrew et al., Structured Methods: Merging Models, Techniques, and CASE, McGraw-Hill, New York, 1993.
- Jorgensen, Paul C., An operational common denominator to the structured real-time methods, Proceedings of the Fifth Structured Techniques Association (STA-5) Conference, Chicago, May 11, 1989.
- Jorgensen, Paul C., System testing with pseudo-structures, Amer. Programmer, Vol. 7, No. 4, pp. 29–34, April 1994.

### Exercises

- 1. One of the problems of system testing, particularly interactive systems, is to anticipate all the strange things the user might do. What happens in the SATM system if a customer enters three digits of a PIN and then leaves?

- 2. To remain “in control” of abnormal user behavior (the behavior is abnormal, not the user), the SATM system might introduce a timer with a 30-second time-out. When no port input event occurs for 30 seconds, the SATM system asks if the user needs more time. The user can answer yes or no. Devise a new screen and identify port events that would implement such a time-out event.

- 3. Suppose you add this time-out feature to the SATM system. What regression testing would you perform?

- 4. Make an additional refinement to the PIN Try finite state machine (Figure 14.6) to implement your time-out mechanism, then revise the thread test case in Table 14.3.

- 5. The text asserts that “the B1 function button occurs in five separate contexts (screens displayed) and has three different meanings.” Examine the 15 screens (points of event quiescence) and decide whether a B1 keystroke has three or five different logical meanings.

- 6. Does it make sense to use test coverage metrics in conjunction with operational profiles? Discuss this.

## Chapter 15

## Interaction Testing

Faults and failures due to interaction are the bane of testers. Their subtleties make them difficult to recognize and even more difficult to reveal by testing. These are deep faults, ones that remain in a system even after extensive thread testing. Unfortunately, faults of interaction most frequently occur as failures in delivered systems that have been in use for some time. Typically, they have a very low probability of execution, and they occur only after a large number of threads have been executed. Most of this chapter is devoted to describing forms of interaction, not to testing them. As such, it is really more concerned with requirements specification than with testing. The connection is important: knowing how to specify interactions is the first step in detecting and testing for them. This chapter is also a somewhat philosophical and mildly mathematical discussion of faults and failures of interaction; we cannot hope to test something if we do not understand it. We begin with an important addition to our five basic constructs and use this to develop a taxonomy of types of interaction. Next we develop a simple extension to conventional Petri nets that reflects the basic constructs, and then we illustrate the whole discussion with the simple automated teller machine (SATM) and Saturn windshield wiper systems, and sometimes with examples from telephone systems. We conclude by applying the taxonomy to an important application type: client-server systems.

### 15.1 Context of Interaction

Part of the difficulty of specifying and testing interactions is that they are so common. Think of all the things that interact in everyday life: people, automobile drivers, regulations, chemical compounds, and abstractions, to name just a few. We are concerned with interactions in software-controlled systems (particularly the unexpected ones), so we start by restricting our discussion to interactions among our basic system constructs: actions, data, events, ports, and threads. One way to establish a context for interaction is to view it as a relationship among the five constructs. If we did this, we would find that the relation InteractsWith is a reflexive relationship on each entity (data interact with data, actions with other actions, and so on). It also is a binary relationship between data and events, data and threads, and events and threads. The data modeling approach is not a dead end, however. Whenever a data model contains such pervasive relationships, that is a clue that an important entity is missing. If we add some tangible reality to our fairly abstract constructs, we get a more useful framework for our study of interaction. The missing element is location, and location has two components: time and position. Data modeling provides another choice: we can treat location as a sixth basic entity, or as an attribute of the other five. We choose the attribute approach here.

What does it mean for location (time and position) to be an attribute of any of the five basic constructs? This is really a shortcoming of nearly all requirements, specification notations, and techniques. (This is probably also the reason that interactions are seldom recognized and tested.) Information about location is usually created when a system is implemented. Sometimes location is mandated as a requirement — when this happens, the requirement is actually a forced implementation choice. We first clarify the meaning of the components of location: time and position.

We can take two views of time: as an instant or as a duration. The instantaneous view lets us describe when something happens — it is a point when time is an axis. The duration view is an interval on the time axis. When we think about durations, we usually are interested in the length of the time interval, not the endpoints (the start and finish times). Both views are useful. Because threads execute, they have a duration; they also have points in time when they execute. Similar observations apply to events. Often, events have very short durations, and this is problematic if the duration is so short that the event is not recognized by the system.

The position aspect is easier. We could take a very tangible, physical view of position and describe it in terms of some coordinate system. Position can be a three-dimensional Cartesian coordinate system with respect to some origin, or it could be a longitude–latitude–elevation geographic point. For most systems, it is more helpful to slightly abstract position into processor residence. Taken together, time and position tell the tester when and where something happens, and this is essential to understanding interactions.

Before we develop our taxonomy, we need some ground rules about threads and processors. For now, a processor is something that executes threads or a device where events occur.

- 1. Because threads execute, they have a strictly positive time duration. We usually speak of the execution time of a thread, but we might also be interested in when a thread occurs (executes). Actions are degenerate cases of threads, therefore, actions also have durations.

- 2. In a single processor, two threads cannot execute simultaneously. This resembles a fundamental precept of physics: no two bodies may occupy the same space at the same time. Sometimes threads appear to be simultaneous, as in time-sharing on a single processor; in fact, time-shared threads are interleaved. Even though threads cannot execute simultaneously
