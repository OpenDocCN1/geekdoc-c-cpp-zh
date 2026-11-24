The receiveEvent operation reads the agent's space s and adds the event e if it is not already in the space. It signals completion on the synchronous channel receiveEvent concurrently. This is safe to do, since no operations that read the agent's space (e.g., another receiveEvent) will be able to continue until the space channel is written to.

Finally, the printSpace operation reads the agent's name n and space s, and prints them on the console before replying to the synchronous channel printSpace. Similarly to the sendEvent operation, it creates an auxiliary procedure printE to take an event argument e and print it, and uses the higher-order iter function to print all the events in the agent's space.

As in Pic, it is critical to liveness to write state variables back on channels after reading them in each operation. It is particularly important to consider branching instructions, where at every branch, we must write state values back. For example, in the receiveEvent operation, if the event e is already in the agent's space s, it is easy to forget to write s back on the space channel. Such a mistake would prevent any future operations that read the space from proceeding, impeding progress.

# ### 11.5.3 Event Behavior

We write the Event behavior as described in figure 11.17. The Event definition also follows the pattern of a join definition with a set of channels representing its internal state and a record of operations exported to act on it. The internal state includes: a publisher agent, the agent whose space contains the event, and the event's content. The two main operations are to publish and to print the event. Three auxiliary operations to read the event state are: getPublisher, getSpace, and getContent.

The publish operation sends a message to the space agent to add the event (using receiveEvent) and it also broadcasts the event to all the space agent's friends and the publisher agent's friends (using sendEvent). Finally, it replies on the synchronous channel publish to signal operation completion.

The print operation reads the state channels publisher, space, and content and writes them back to reestablish the state invariant; it uses the toString operation on agents (see figure 11.14) to print the event's information on the console; and finally, it replies on the synchronous channel print to signal operation completion.

The three state reading operations getPublisher, getSpace, and getContent read the corresponding state channel, write its value back, and reply to the synchronous channel the string representation of the state. In the case of publisher p and space s agents, using the toString operation on agents as before, and in the case of the content e using the string itself.

As in the case of Pic, maintaining the invariant of the state channels being repopulated after each operation was relatively easier than in the case of the agent,