continuously. Applications that produce or consume data continuously are known as *data streaming applications*.

*Mobile devices* refers to laptops, personal digital assistants, cellular phones, robots, cameras, cars, planes, or other devices that can change physical location and can become connected or disconnected at any time. Typically, mobile devices are highly heterogeneous, and can have significant constraints in terms of processing speed, wireless network access, memory size, and availability (due to being powered by batteries with limited life time.)

Finally, *mobile users* refers to the need of humans to access information and applications from anywhere anytime, even while traveling to different speeds and enjoying different levels of connectivity.

Mobility enables dynamically adaptable applications, real-time streaming data analyses, and information access through heterogeneous devices and from disparate geographical locations. Mobility enables computing with sparse data sets in different application domains, including agriculture, space exploration, weather monitoring and forecasting, and environmental sciences. However, mobility also adds a new dimension of complexity to consider in distributed software development.

# 1.2 Models of Computation

Theoretical models of computation are critical to be able to reason about properties of software, including the programming languages used to develop the software. Examples of software properties include expressive power, correctness, performance, and reliability. Models of computation also help programming language designers and application developers organize software artifacts to handle complexity and promote reusability and composability.

Church (1941) and Kleene created the $\lambda$ calculus in the 1930s. The calculus is at the heart of functional programming languages. It is Turing-complete, that is, any computable function can be expressed and evaluated using the calculus. It is useful to study sequential programming language concepts because of its high level of abstraction.

Milner et al. (1992) created the $\pi$ calculus, which models concurrent computation in terms of communicating processes, which can dynamically change their communication topology. Milner et al. have developed a theory of equivalence of processes that uses a technique called *bisimulation*, whereby two processes are considered equivalent if they can indefinitely mimic each other's interactions with any environment.

Hewitt et al. (1973) created the *actor* model of concurrent computation in the 1970s. Agha (1986) refined it to model open distributed systems. Actors model concurrent units of computation, which communicate by asynchronous and guaranteed