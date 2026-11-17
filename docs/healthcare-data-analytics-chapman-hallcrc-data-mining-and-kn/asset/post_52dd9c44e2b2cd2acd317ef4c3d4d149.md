
illegibility and incorrectness. Improved legibility is able to both reduce errors and reduce the amount of time clinical staff spends deciphering handwriting. Meanwhile, a “complete” order contains all necessary information to successfully place an order, while a “correct” order meets the requirements for safe and effective patient care. Needless to say, most CPOE systems are designed to ensure that both conditions are satisfied.

- 2. Providing patient-specific clinical decision support: A successful CPOE system should be able to generate decision support recommendations based on a patient’s individual conditions. It should be able to generate a safety net for the clinician by merging patient-specific information (age, allergies, existing medications, etc.) with the general rules for proper practice. It should also improve patient care by promoting evidence-based clinical practice guidelines through factors such as order history or computer-based advice.

- 3. Optimizing clinical care: As the clinicians become accustomed to a CPOE system, they consider ways of customizing it so that their work becomes easier and more effective. Not only does this cater the system to the user’s liking, but it could reduce the potential for violations such as inappropriate testing. For example, at Vanderbilt University, users of a system called WizOrder were encouraged to modify the program so that they could create Registry Orders where billing information would be more easily transferred. The challenge, in this case, comes from the need to improve the effectiveness of the system while maintaining usability. Thus, it is generally left up to the user to design a system that is able to successfully balance these two issues.

- 4. Providing just-in-time focused education relevant to patient care: Most CPOE systems provide useful educational prompts and links to more detailed description about their material, with the interface designed in a manner that encourages their use. These can be used in treatment summaries or through a corresponding web browser. Such links have the benefit of assisting the clinician with more complex orders.

### Benefits and Challenges

The benefits of CPOE systems are that they can improve clinical productivity, provide solid educational support, and positively impact how patient care is given. They also make order entry much easier for both the clinician and the user, providing a computerized framework for placing orders. Thus, issues such as sloppy handwriting are nonexistent, while typos may be corrected through a built-in autocorrect feature. On the other hand, the manner in which error checking is handled may result in placing the orders containing unidentified errors. This could be especially dangerous if the order happens to be costly and critical to the patient’s survival. If there is an error in it, then whatever money was spent on the order may get wasted. Worse yet, the patient’s life may be in danger. Computerized order entry systems also have the disadvantage of relying on an Internet-based framework, meaning occasionally bad transmissions and server problems are inevitable.

## 19.5 Diagnostic Decision Support

Diagnostic Decision Support Systems are designed to “diagnose” diseases and conditions based on the parameters given as the input. In formal terms, diagnosis can be defined as “the process of determining by examination the nature and circumstances of a diseased condition [27].” What this means is that clinicians study the patient’s history before the illness has begun, how the illness came to be, and how it has affected the patient’s current lifestyle [28]. Additionally, clinicians must ensure that the patient recognizes the seriousness of the disease and how to properly treat it.

Diagnostic Decision Support Systems attempt to replicate the process of diagnosis in a computerized format. The patient is asked a series of questions, and then a hypothetical diagnosis or set of possible diagnoses is output to him/her. The most user-centered systems give questionnaires inquiring about everything from the patient's family history to the patient's current health conditions. Upon completion, the patient is given a printout summarizing the conclusions drawn by the system and then suggesting possible courses of action. Similarly, there are certain medical websites sometimes offering diagnostic tools for assessing patients and recommending possible courses of treatment. A good example is Mayo Clinic's depression test [29]. It asks the patient to answer a series of questions relating to symptoms, family history, etc. (Figure 19.2). It then uses the answers to determine whether it would be a good idea to consult a professional psychiatrist for further examination.

| If you scored... | You may have... |
| :--- | :--- |
| 54 & up | Severe depression |
| 36 - 53 | Moderate/severe depression |
| 22 - 35 | Mild to moderate depression |
| 18 - 21 | Borderline depression |
| 10 - 17 | Possible mild depression |
| 0 - 9 | No depression likely |
| | This is not meant as a diagnosis tool. |

FIGURE 19.2: The scoring criteria for Mayo Clinic's depression test. It explicitly states that it is not meant to be used as a diagnostic tool.

An organization known as the Foundation for Informed Medical Decision Making (FIMDM) has worked to expand upon the traditional diagnostic decision support process by focusing primarily on treatment decisions that take into account the patient's personal preferences in terms of health outcomes. Specifically, they use video clips to depict the possible outcomes of each treatment, giving the patient an idea of what the experiences relating to these outcomes will be like and better preparing the patient for the clinical decision-making process. FIMDM provides tools for many diseases, ranging from breast cancer to coronary artery disease. Offline CD-ROM-based software also exists for diagnostic decision support. Interestingly, in some instances, such software actually provides deeper and more detailed diagnostic information than what is available on the World Wide Web. For example, the American Medical Association has the “Family Medical Guide.” This is a multilevel software package consisting of seven different modules:

- 1. A listing of possible diseases, disorders, and conditions.
- 2. A map of the human body.
- 3. A symptom check for the purposes of self-diagnosis and/or hypothesizing.
- 4. A description of the ideal body.
- 5. A description of possible injuries and emergencies that require immediate attention.
- 6. Diagnostic imaging techniques.
- 7. Suggestions for how the patient's caregivers may properly care for him.

1 http://www.informedmedicaldecisions.org/

The program contains a large number of symptom flow charts, accessible through either pain-site diagrams or body system diagnosis. This is where the patient's personal inquiry comes into play: each chart contains a series of questions that require him/her to answer "Yes" or "No". Upon completion, the answers are tallied up, and a patient-specific recommendation is made based on the answers provided.

There is a considerable disagreement regarding how specific computer-generated medical advice should be provided. The common belief is that too much computerized advice will break patient/clinician relations, leading patients to self-diagnose without any formal evaluation. Fortunately, medical websites offering decision support usually give a list of options rather than a rigid diagnosis. They will usually assess patient symptoms and then devise a list of possible causes (with links for further reference), aiding him/her in deciding what condition they might have while leaving a reasonable amount of leeway to make a decision on their own. The Mayo Clinic website, for example, offers "Health Decision Guides" for a small number of diseases and conditions. These give basic information, such as the nature of the condition at hand, how it is diagnosed, and a detailed description of possible treatment options (including the pros and cons of each treatment). Each page is complemented by video clips that visually and verbally describe the condition. The purpose of such a page is not necessarily to provide the patient with a specific diagnosis but to give them more concrete background information so that they may come to a more informed conclusion with his/her clinician.

## 19.6 Human-Intensive Techniques

In general, there are two factors that must be considered when evaluating a clinician's ability to make a successful diagnostic or treatment-related decision: the extent of the clinician's medical knowledge and how well he/she is able to apply it to clinical problem solving [30]. Thus, when building a CDSS, one should account for the knowledge it will embody along with how it will be applied. Pragmatically, a system with little knowledge will be perceived as "dumb," while one with a limited number of knowledge-based applications will be perceived as exercising "poor judgment." Therefore, when designing a CDSS, we need a concrete methodology for implementing a knowledge base that is both extensive and reliable. This means that one will need to understand how to implement an appropriate amount of factual knowledge along with a reliable system of judgment that reaches the root of the problem and solves it, while discarding any irrelevant information.

In this section, we study a critical component of implementing a steady knowledge base, namely, the acquisition of knowledge through basic human interaction. We study how knowledge is acquired by analyzing real-life thought processes, as well as knowledge and beliefs, and then we use the results of this analysis to create a factual/judgmental knowledge base. This information is normally obtained by either physically interacting with real-life clinical "experts" or giving them direct access to a computer program that stores whatever information they can offer into its knowledge base.

There are quite a few reasons why “expert” knowledge is valuable in clinical decision support [30].

- Knowledge preservation: We wish to obtain private knowledge that would not otherwise be documented or recorded. This is so that, if the expert retires or passes away, the more esoteric but important aspects of his/her knowledge will remain within the CDSS.
