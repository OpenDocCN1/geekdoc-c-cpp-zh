
using DXplain for diagnostic recommendation [14]. DXplain has also been frequently demonstrated to give very accurate diagnoses. For example, in a 2012 study conducted by Lehigh University, the system was compared with four other CDSS. The conclusion drawn was that it was second only to Isabel (discussed below) in terms of accuracy [15].

- Isabel [16]: This is one of the most comprehensive CDSS available. Like DXplain, it is a web-based system designed with physician usability in mind. Originally, it focused mainly on pediatrics, but it was soon expanded to cover adult symptoms. Isabel contains two subsystems: a diagnostic checklist utility and a knowledge mobilizing utility. The diagnosis checklist tool enables physicians to enter patient demographics and clinical features into the system, which then returns a set of recommended diagnoses. The knowledge mobilizing utility may then be used to research additional information about the recommended diagnoses [3].

Isabel has been demonstrated to give exceptionally accurate diagnoses of most patient cases. In the Lehigh University study, for example, it was shown to be the most accurate of the five systems tested. Other studies, such as a 2003 study conducted by the Imperial College School of Medicine, have also demonstrated this system to be very accurate [17]. Unfortunately, Isabel is a relatively new CDSS and, thus, more extensive testing must be performed in order to give a firm assessment of its overall reliability.

## 19.3 Various Types of CDSS

There are two main types of clinical decision support systems: Knowledge-Based and Nonknowledge-Based.

### 19.3.1 Knowledge-Based CDSS

Contemporary CDSS are rooted in early expert systems. These systems attempted to replicate the logic and reasoning of a human decision maker, reaching firm decisions based on existing knowledge. Knowledge-based CDSS rose out of the intuitive realization that medicine was a good field for applying such knowledge. A computer could (theoretically) mimic the thought processes of a real-life clinician and then give a finalized diagnosis based on the information at hand (Figure 19.1).

During the 1990s and 2000s, however, CDSS moved away from attempting to make rigorous clinical decisions in favor of offering a variety of possible diagnostic/treatment options and then allowing the clinician herself to make a finalized decision [7]. There are multiple reasons for this change in focus. These include an underlying fear of computers being inherently prone to errors, the realization that artificial intelligence still had a long way to go before it could successfully mimic the knowledge and reasoning skills of real-life clinicians, the infringement computerized decision making placed on physician/patient relations, etc. Thus, today’s CDSS present a variety of diagnostic/treatment options to clinicians, allowing them to evaluate first-hand the patient’s symptoms and personal testimonies while utilizing the systems as reference points for possible diagnoses.

Knowledge-based CDSS are those with a built-in reference table, containing inbred information about different diseases, treatments, etc. They use traditional AI methods (such as conditional logic) to reach decisions on courses of treatment. There are three main parts to a knowledge-based CDSS. They are the knowledge base, the inference engine, and the user communication method.

The knowledge base is essentially a compiled information set, with each piece of information structured in the form of IF-THEN rules. For example, IF a new order is placed for a slowly-changing blood test, AND if the blood test was ordered within the past 48 hours, THEN we alert the

![](img/50a51346ec471db6f667fc996890a01c_645_0.png)

FIGURE 19.1: A general knowledge-based clinical decision support system.

physician to the possibility of duplicate test ordering. The knowledge base functions in conjunction with whichever algorithmic structure the system uses for its analysis. To put it simply, the user inputs patient information, and then the system searches through its knowledge base for matching diseases or treatment possibilities [2].

The inference engine applies a system of logic to the knowledge base, allowing it to "become smarter" by establishing new and/or updated knowledge. It contains the necessary formulae for combining the rules in the knowledge base with any available patient data, allowing the system to create patient-specific rules and conditions based on its knowledge of both the patient's medical history and the severity of his/her current condition. A particularly important aspect of the inference engine is its mutual exclusion from the knowledge base. Because CDSS development is very time consuming, reusability is key. Anybody should be allowed to construct a new CDSS through an existing inference engine. Unfortunately, most real-life systems are developed with a specific goal in mind (for example, diagnosing breast cancer). Thus, it is either difficult or impossible to use them beyond their intended purpose.

Finally, the user communication method is where the clinician himself inputs the patient's relevant data and then receives the corresponding results. In some CDSS, the patient data must be manually entered. Most of the time, however, patient data is provided through a computer-based record. The record is inputted either by the clinician or an external lab or pharmacy and is, thus, already electronically scaled. It is the clinician's job to properly manipulate the system to obtain the outcome she wishes. Diagnostic and treatment outcomes are generally represented as either recommendations or alerts. Occasionally, if an alert has been generated after an initial order was placed, automated emails and wireless notifications will be sent.

The usual format for a knowledge-based CDSS is that the clinician is asked to supply a certain amount of input, which is then processed through both the system's knowledge base and reasoning engine. It then outputs a series of possible diagnostic or treatment options for her.

#### 19.3.1.1 Input

While there is substantial variance in the manner in which clinical information is entered into a CDSS, most systems require the user to choose keywords from his/her organization's word dictionary. The challenge clinicians typically face with this requirement is that different CDSS have different word vocabularies. The quality of output in a CDSS depends on how well its vocabulary matches the clinician's keywords. In general, however, items related to the patient's medical history and current symptoms are going to be the suggested input.

One potentially effective method of giving detailed input is to use an explicitly defined time model, in which the user specifies various time intervals and the events that occurred within them. Unfortunately, this complicates user input and would, thus, likely prove too cumbersome for the average clinician. A simpler solution would be to use an implicit time model, in which broad temporal information is part of the suggested user input (for example, history of recent exposure to strep) [7]. While this simplified approach has the disadvantage of temporal ambiguity (does “recent” mean “just last week” or “last year”), it has proven to be a viable method of measuring time in a CDSS.

#### 19.3.1.2 Inference Engine

The inference engine is part of the CDSS that combines user input with all other necessary data to derive a final list of “decisions.” To avoid confusion, this process is usually hidden from data user. There are many different methods of analyzing user input and devising results from it. One popular method is the utilization of production rules. These are logical IF–THEN statements that, when combined, form concrete solutions to problems. MYCIN is an example of a popular CDSS that uses production rules. However, the most popular method of probabilistic estimate in an inference engine is Bayes’ Rule, which computes the conditional probabilities [7]. In mathematical terms, suppose we wish to compute the probability of event A given event B, (or Pr(A|B)). As long as we already have Pr(B|A), along with “prior probabilities” (Pr(A) and Pr(B)) at our disposal, we may use Bayes’ Rule to compute Pr(A|B) as follows:

```
Pr(A|B) = \frac{Pr(A) \cdot Pr(B|A)}{Pr(B)} (19.1)
```

To give a practical example, suppose we wish to learn the likelihood of a patient having hepatitis given that she has jaundice. (i.e., “Pr(hepatitis|jaundice)”). To compute this probability, we begin by computing a more obvious probability: Pr(jaundice|hepatitis). Intuitively, this could be solved by studying an established series of patients with hepatitis and then calculating the ratio of patients with jaundice to the total number of patients. We would then plug the resulting probability into Bayes’ Rule, along with the general likelihoods of hepatitis and jaundice among the total patient population (“Pr(hepatitis)” and “Pr(jaundice),” respectively). We, thus, obtain the following:

```
Pr(hepatitis|jaundice) = \frac{Pr(hepatitis) \cdot Pr(jaundice|hepatitis)}{Pr(jaundice)} (19.2)
```

The result is an estimate of the patient’s likelihood of having hepatitis, given the presence of jaundice.

In medicine, there is the challenge of computing the likelihood of two disjoint yet potentially related events happening simultaneously in a patient [7]. For example, suppose we wish to compute the probability of a patient having both pneumonia and an abnormal chest radiograph:

```
Pr(pneumonia + abnormal CXR) (19.3)
```

Intuitively, it would appear that the solution is as follows:

```
Pr(pneumonia + abnormal CXR) = Pr(pneumonia) \cdot Pr(abnormal CXR) (19.4)
```

Unfortunately, this formula will not work since the probabilities for pneumonia and abnormal chest radiography are typically very small. Thus, we would obtain an absurdly small probability for both occurring simultaneously, even though we know patients with pneumonia typically have abnormal chest radiographs. Fortunately, we may modify the formula to give a more accurate
