
prediction by multiplying the probability that a patient has pneumonia with the probability that she has an abnormal chest radiograph given the presence of pneumonia:

```
Pr(pneumonia + abnormal CXR) = Pr(pneumonia) · Pr(abnormal CXR|pneumonia) (19.5)
```

This will give us a much higher, and thus more accurate, probability estimate. In general terms, we compute the probability of conditions “A” and “B” existing simultaneously in the following manner:

```
Pr(A + B) = Pr(A) · Pr(B|A) (19.6)
```

By slightly rearranging this equation, we obtain Bayes’ Rule:

```
Pr(A|B) = Pr(A) · Pr(B|A) / Pr(B) (19.7)
```

A major roadblock when implementing Bayes’ Rule is the possibility of a patient having multiple symptoms. Fortunately, this problem is slightly neutralized by the fact that most diseases are mutually exclusive of one another. With that said, a frame-based version of Bayes’ Rule is used for taking all possible diseases into account. Iliad [11] is an example of a CDSS that successfully uses this mechanism. It uses a cluster-based framework that categorizes potential diagnoses by a common underlying thread (for example, chest pains). The logic used in these clusters is based not only on the dependencies of these possible diagnoses but also a user’s understanding of how they would be categorized. For this very reason, Iliad uses Boolean statements [11]. Likewise, a Bayesian Network could be established through a series of Bayes’ Rule implementations. This is essentially a graphical framework representing the cause-and-effect relationships of different events.

## 19.3.1.3 Knowledge Base

Naturally, for a CDSS to be successful, it must possess some form of medical knowledge. Furthermore, this knowledge must be implemented in whichever format the inference engine uses. Thus, a knowledge base must be created. The knowledge base contains all necessary medical information along with any rules or conditions necessary for analysis. For example, if the engine uses Bayes’ Rule, medical knowledge must be encoded in such a manner that it allows for computation with this method of probabilistic estimates.

There are four forms of knowledge representation: logic, procedural, graph/network, and structured systems [18]. Logic is widely considered to be the most common form of knowledge representation. Medical knowledge is typically divided into two categories: declarative and procedural. Declarative knowledge consists of basic sentences and propositions stating hard facts, while procedural knowledge gives a more linear description of what actions or conclusions are feasible given the knowledge at hand. Graph/network representation is, as the name suggests, knowledge representation through the use of a graphical or network-based system (for example, DXplain [13]), while structured knowledge is a categorized knowledge base.

Unfortunately, there is a crucial challenge in the implementation of knowledge bases that emphasize disease and treatment probability: many real-life probabilities in the clinical environment are unknown. While medical literature and consultation are certainly useful in terms of obtaining these probabilities, they often contain disparate numbers and estimates from one another, leaving the physician to guess the correct estimate. Furthermore, the probabilities of most diseases are dependent not only on specific symptoms but also on external factors such as the patient’s geographic location and other demographic information. Lastly, knowledge bases must be regularly updated as new information becomes available. This is an ongoing issue with no clear solution, since many CDSS begin life as funded academic projects, for which maintenance must cease once funding has stopped.

## 19.3.1.4 Output

The output of a CDSS is generally in the form of a probabilistically ranked list of solutions. Generally, this list is in ASCII text format, but it may also be graphical. In some cases, factors other than probability are used in the ranking process. For example, in DXplain, diseases that are not necessarily likely but very risky when misdiagnosed are given special rank privileges. In fact, generally speaking, physicians are more interested in the least likely diagnoses than in the most likely ones, since less likely diagnoses are much easier to overlook.

## 19.3.2 Nonknowledge-Based CDSS

Nonknowledge-based CDSS differ from knowledge-based ones in that, rather than a user-defined knowledge base, they implement a form of artificial intelligence called Machine Learning. This is a process by which a system, rather than consulting a precomposed encyclopedia, simply “learns” from past experiences and then implements these “lessons” into its knowledge base. There are two popular types of Nonknowledge-based CDSSs: Artificial Neural Networks and Genetic Algorithms [7].

### 19.3.2.1 Artificial Neural Networks

Artificial Neural Networks (ANN) simulate human thinking by evaluating and eventually learning from existing examples/occurrences [19]. An ANN consists of a series of nodes called “neurones” (corresponding to the “neurons” in the human brain) and the weighted connections (corresponding to nerve synapses in the human brain) that unidirectionally transmit signals between them. An ANN contains three different components: input, output, and a hidden data processor. The input segment receives the data, while the output segment gives the finalized results. The data processing component, meanwhile, acts as an intermediary between the two. It processes the data and then sends the results to the output segment.

The structure of an ANN is very similar to that of a knowledge-based CDSS. However, unlike knowledge-based CDSS, ANNs do not have predefined knowledge bases. Rather, an ANN studies patterns in the patient data and then finds correlations between the patient’s signs/symptoms and a possible diagnosis. Another significant difference is that knowledge-based CDSSs generally cover a much wider range of diseases than ANNs.

In order to function properly, ANNs must first be “trained.” This is done by first inputting a large amount of clinical data into the neural network, analyzing it, and then hypothesizing the correct output. These educated guesses are then compared to the actual results, and the weights are adjusted accordingly, with the incorrect results being given more weight. We continue to iteratively run this process until a substantial number of correct predictions have been made.

The advantage of using ANN is that it eliminates the need for manually writing rules and seeking expert input. ANNs can also analyze and process incomplete data by inferring what the data should be, with the quality of analysis being consistently improved as more patient data is analyzed. Unfortunately, ANNs also have certain disadvantages. Due to their iterative nature, the training process is very time consuming. More importantly, the formulas/weights that result from this process are not easily read and interpreted. Therefore, with the system being unable to describe why it uses certain data the way it does, reliability is a major issue.

Nevertheless, ANNs have proven to be very successful in terms of predicting such diseases as oral cancer and myocardial infarction. They have also been successfully used for the prediction of chronic diseases such as breast cancer recurrence [20] and have even shown promise in aiding the field of dentistry [21]. Thus, they are widely considered to be a viable method of clinical decision making.

### 19.3.2.2 Genetic Algorithms

The other key example of nonknowledge-based systems is the Genetic Algorithm. Genetic Algorithms are based on Charles Darwin’s theories of natural selection and survival of the fittest. Just as species change in order to adapt to their environment, genetic algorithms regularly “reproduce” themselves in order to better adapt to the task at hand. As with Darwin’s theory of “survival of the fittest,” genetic algorithms generally begin by attempting to solve a problem through the use of randomly generated solutions [22]. The next step is to evaluate the quality (i.e., “fitness”) of all the available solutions through the use of a “fitness function.” The solutions are ranked by their fitness scores, with the more fit solutions having greater likelihood of “breeding” new solutions through the mutual exchange among themselves. These new solutions are evaluated similarly to their parent solutions, and the process iteratively repeats until an optimal solution is found. Because of their more cumbersome nature, genetic algorithms have seen less use in clinical decision support than artificial neural networks. Nonetheless, they have been successfully used in fields such as chemotherapy administration and heart disease [23, 24].

## 19.4 Decision Support during Care Provider Order Entry

Care Provider Order Entry (CPOE) systems are decision support systems that allow clinicians to electronically input medical orders for whichever patients they are treating. Specifically, clinicians log in to a system and load their CPOE module and select the patient they are placing the order for. They write out the order and after successful review and modification, the order will be placed [25]. Here is an example of a typical care provider order entry form:

While the CPOE’s methodology depends on the clinician’s specific domain, it is generally believed that allowing the physician to place an order and then providing feedback if the order is believed to be incorrect is the best way of handling care provider order entry. There are two reasons why this is preferred. One is that waiting on warning the physician of an inappropriate order until after it has been placed allows him/her to devise his/her own preferred course of action, discouraging overreliance on CDSS. The other reason is that a delay in warning the physician gives him/her the opportunity to correct any errors the system has detected. Whereas earlier warnings might overlook the errors and leave more room for mistakes.

In general, CPOE responsiveness depends on creating orders at the appropriate clinical level (i.e., the clinician’s level of expertise and the user’s specific condition). Unfortunately, because physicians and nurses generally have different ways of viewing these orders than the people carrying them out (pharmacists, radiologists, etc.), there tends to be confusion between the more general order of a physician and the corresponding technical terms for its content by whichever ancillary departments he/she consults. The accepted solution to this problem is for CPOE systems to avoid asking clinicians to perform tasks that fall outside their line of expertise. Pharmacists, for example, typically use pharmacological systems to fill and dispense whatever is specified in the CPOE system. If a higher level order is specified by the physician, the CPOE system could evaluate the pharmacy’s own terminology and floor stock inventory and then determine the correct item to give the patient, giving the pharmacist more time to evaluate factors such as the order’s clinical validity, safety, and efficiency [7].

### Roles of Decision Support within CPOE—Decision support has several roles in CPOE [25]:

- 1. Creating legible, complete, correct, rapidly actionable orders: A CPOE system is able to avoid many of the traps/fallings that often come with handwritten reports [26]. For example,
