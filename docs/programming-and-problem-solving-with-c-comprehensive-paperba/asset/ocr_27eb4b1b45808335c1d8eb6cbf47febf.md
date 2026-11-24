The output from this phase is a set of CRC cards representing the core classes in the problem solution. The responsibilities for each class are listed on the card, along with the classes with which each responsibility must collaborate.

# Responsibility Algorithms

Eventually, the algorithms must be written for the responsibilities. Because we focus on data rather than actions in the object-oriented view of design, the algorithms for carrying out responsibilities tend to be fairly short. For example, knowledge responsibilities usually just return the contents of a variable in the object or send a message to another object to retrieve one of its attributes. Action responsibilities are a bit more complicated, often involving calculations. Thus the functional decomposition method of designing an algorithm is often appropriate for behavior responsibility algorithms.

# A Final Word

To summarize, functional decomposition design methods focus on the process of transforming the input into the output, resulting in a hierarchy of tasks. By contrast, object-oriented design focuses on the data objects that are to be transformed, resulting in a hierarchy of objects. The nouns in the problem description become objects; the verbs become responsibilities. In a top-down design, the verbs are the primary focus; in an object-oriented design, the nouns are the primary focus.

The methodology that we have described makes use of the CRC card. This card is simply a notational device to help you organize your classes; its use is not a methodology.

# BACKGROUND INFORMATION

# What's the Best Solution?

As we discuss OOD, keep in mind that many different correct solutions exist for most problems. The techniques we use may seem imprecise, especially when contrasted with the precision required by the computer. In fact, the computer merely demands that we express (code) a solution precisely. The process of deciding which particular solution to use involves the skills of judgment and reasoning. It is our human ability to make choices without having complete information that enables us to solve problems.

![](bbox=[0.58, 0.58, 0.82, 0.73])

For example, in developing a simulation of an air traffic control system, we might decide that airplanes and control towers are objects that communicate with one another. Alternatively, we might decide that pilots and controllers are the objects that communicate, as shown in FIGURE 15.10. This choice affects how we subsequently view the collaborations, and hence the responsibilities that we assign to the objects. Either choice can lead to a working application. We may simply prefer