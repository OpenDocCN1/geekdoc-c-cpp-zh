# Specific Issues for Lethality

# What to Represent

BASED ON THE REQUIREMENTS of the formalisms derived in the previous chapter, we now need to determine how to ensure that only ethical lethal behavior is produced by a system that is capable of life-or-death decisions. This requires us to consider what constitutes the constraint set C as previously described, in terms of both what it represents and how to represent it in a manner that will ensure that unethical lethal behavior is not produced.

The primary question is how to operationalize information regarding the application of lethality that is available in the LOW and ROE, which prescribes the “what is permissible,” and then to determine how to implement it within an intelligent robotic architecture, specifically a hybrid deliberative-reactive one [Arkin 98]. Reiterating from the last chapter: the set of ethical constraints C defines the space where a lethal action constitutes a valid permissible or obligated response. The application of lethal force as a response must be constrained by the LOW and ROE before it can be employed by the autonomous system.

We are specifically dealing here with “bounded morality” [Allen et al. 06], a system that can adhere to its moral standards within the situations that it has been designed for, in this case specific battlefield missions and not in a more general sense. It is thus equally important to be able to represent these situations correctly to ensure that the system will indeed provide the appropriate