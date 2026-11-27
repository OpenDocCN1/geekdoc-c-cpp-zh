contains discrete data to mark the locations, which are usually derived from the hardware level [19]. Sensors are widely utilized to capture changing contextual data and then pass them to the software [18]. Context data may also be generated from the software level. For instance, contextual information can be collected from other applications running in the same or related devices [18].

# 2.2 Context-aware Middleware

Context-aware middleware is widely used for facilitating development and execution of context-aware software [13]. Middleware refers to software systems, which provide an abstraction and mechanisms between network operating system layer and applications layer [20] [21]. Researchers have developed various middleware systems for building and rapidly prototyping context-aware services [22] [23]. As the work in [24] suggests, typical middleware architecture for developing context-aware software contains two key components: context manager and adaptation manager. Context manager captures and manages context from surroundings, and pushes the context changes to adaptation manager. Adaptation manager is responsible for reasoning on the impact of context changes and then choosing proper reactions for applications behaviors.

# 2.3 Context-aware Adaptation

Context-aware adaptation refers to the ability of computing systems to adapt their behaviors or structures to highly dynamic environments without explicit intervention from users, with the ultimate aim of improving the user experience of these computing systems [35]. Context can be used by software through triggering the context adaptation rules. Adaptation rules, which are usually maintained, evaluated and applied by adaptation manager of a context-aware system, define a significant portion of an application’s behavior [13]. We can use an example of a car system to illustrate how an adaptation rule works. Suppose a car installed with an autonomous-driving system (ADS) needs to change lanes. The adaptation rules in ADS need to assure that the car can take this action only if the current context is safe for changing lanes. There should be some additional rules to define what is safe in a real driving environment, which ADS can use to check the safety. If ADS knows the context is safe, it will choose a way to react according to some other rules: changing to left lane or changing to right lane, and in what speed.

# 2.4 Boundary testing

Boundary testing is an important traditional testing technique, which can also be applied to testing context-aware software. With boundary value testing, test cases are designed to take extremes of input domain. The extremes include values of maximum, minimum, inside/outside boundaries, typical values, error values, etc. New challenges emerge when boundary testing is used in testing context-aware software, which may require extra attention.

# 3 Challenges in Testing Context-aware Software

Context-aware capacity imposes many new challenges in developing and testing applications that support context-awareness. After investigating the state of the art in this area, we have identified four main categories of challenges in testing context-aware software: context source, adequacy criteria, adaptation and testing execution. In this section, we provide detailed description for challenges in each category.

# 3.1 Context

Wang et al. [7] argue that the added capabilities of context-awareness introduce a distinct input space. Since context changes can affect software behavior at any point during the execution, context as testing data should be well studied and selected. However, context data retrieved from sensors usually have such characteristics as being inaccurate, inconsistent, and continuous which may increase the difficulty in selecting testing data. In this subsection, we mainly discuss the features of inaccuracy and inconsistency in context data and briefly introduce how continuous context may affect boundary testing.

# 3.1.1 Context Inaccuracy

Sensor data can be inaccurate [25]. Such data should be well sensed before using for testing. Traditional testing methods usually use accurate values as test cases. However, for testing context-aware applications, especially those obtaining data directly from sensors, it is reasonable for testing engineers to question the reliability of the data.

Vaninha et al. [25] illustrate the relationships between the context sources (sensors or software) and defect patterns. They show that context sources are closely related to faults of several types: incompleteness, inconsistency, sensor noise, slow sensing, granularity mismatch, problematic logic, and overlapping sensors. Each fault type is caused by one ore more faults in context sources, such a Camera, GPS, or WiFi. Table 1 (borrowed from [25]) shows the relationship between context sources and fault types, e.g., ambiguity, as one form of incomplete, may be caused by errors in the context source of RFID/NFC, QR-CODE or Clock/Alarm.

The problem of inaccuracy in context data can cause a high-level defect called context inconsistency, which may relate to multiple context sources or is a defect in interpretation from context [25].

# 3.1.2 Context Inconsistency

Context inconsistency occurs when there is at least one contradiction in a computation task’s context [27]. It can be caused by sensor errors or sensor data inaccuracy [11] [12] [25] [26]. Asynchronous updating of context information can also cause the same problem [13]. As a result of the possible