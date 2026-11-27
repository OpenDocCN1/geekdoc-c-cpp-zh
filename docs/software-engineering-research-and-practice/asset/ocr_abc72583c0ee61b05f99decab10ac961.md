besides the interchangeability of models between different modeling tools and processing, the identification of each element present in the source and target models from the tag structure established for the UML. That is, the format of models sharing XMI, allows each element of a model to be mapped and later transformed to different platforms. However, it should be noted that this proposal does not aim to create the mapping of the UML models for a specific platform, but apply existing mappings used in tools created and maintained by companies associated with the OMG.

Therefore, using the structure established by the OMG in which the necessary rules for mappings and transformations are defined and also using the XMI format that organizes all data in a model through its structure tags, tools which offer support to MDA, already implement mappings of the models elements to different platforms. On OMG's web page it is possible to find a list of tools and partner companies that support the MDA, such as CASE tools Enterprise Architect from Sparx Systems company, Rational Software Architect by IBM, Optimal ny Compusware among others.

# D. Code

After the analysis and structuring of the CIM models and later transformations of CIM to PIM and PIM to PSM, the next step is related to the transformation from the platform- specific model to the source code to the specified language. Thus, in this section are covered the activities of the proposed process related to this transformation, namely: transforming model PSM to code, implementation of the behavioral code of classes and finally, the compilation and execution of the test automation tool.

+   1) Transformation from PSM to code

It is important to note that among the classes modeled and undergoing transformations so far, those that represent components of input, output and the SUT's behaviors capture, will have only its structural code generated automatically. The TestCase classes and TestSuit in turn will be transformed and will have their structural and behavioral codes generated automatically by MDA transformations. The behavioral feature of each of these classes is represented by the run() method, which will have its code based on its sequence diagram.

Structurally, the MDA presents all rules and information necessary to map of model elements to code elements of a specific programming language. It is achieved of the several layers of models and meta-models defined in MOF standard. However, the most common mappings and transformations implemented by MDA tools focus on static diagrams and structural transformations as the class diagram. Behavioral diagrams transformations are still poorly supported in tools.

However, once the sequence diagram modeled in this proposal focus on the specific domain of software testing, it is possible to generate a diagram which has exactly what should be present in the final code. Thus, the mapping process can include all the elements of the sequence diagram stablishing a relationship between these model elements and the code elements through the information present in the XMI version of

the model that describes all the graphic components used to model the diagram.

+   2) Behavioral code Implementation

Once all the transformations of PSM to code proposed by the MDA have been finished, all structural code and part of the behavioral code of the test automation tool is complete. However, it should still be performed behavioral implementations of the methods of the sub classes of component classes. These implementations must be carried out by a programmer, once the modeling of these methods can result in very complex models.

+   3) Compiling and running the program

Finally, after the completion of all activities previously described, the proposed process has achieved its end. Then the compilation of the code using an appropriate compiler for the target language must be performed, enabling the running of the tool responsible for automatically execute test cases modeled.

# IV. RESULTS ANALYSIS

To analyze the results of this proposal, it was conducted an experimental test, in which were used a test case of an automotive automobile headlamp control system, controlled to a light sensor and a three-position key, On, Off and Automatic adapted from Bringham and Kramer [17]. It was also adopted the MDA tool Enterprise Architect as a modeling tool. The full experimentation can be found in Shirado [28].

It was observed that few works deal with the automatic transformation of CIM to PIM, being this fact observed as a great difficulty related to the MDA approach. Most of the analyzed works deal with the PIM-PSM-code transformation, executing CIM to PIM transformation manually. This fact is due to the lack of specific rules and artifacts that define which elements should be used on the CIM and consequently there is no standardization for mapping CIM-PIM. This can be observed in several works [24], [23], [26], [27].

In front of this fact, the creation of the experimental test form and the BNF syntax demonstrated the feasibility of converting CIM to PIM for a specific test case, which made possible to make a mapping of elements aiming the transformation of the CIM model to PIM models of class and sequence diagrams. In this way, it is possible that, from the CIM model, automatic transformations be carried out from a mapping of the BNF syntax elements defined in this study to the tags of an XMI document of classes/sequence diagrams. This task should be done by means of a transformation tool that obeys the rules stablished on XMI standard and the syntax defined in this study.

In addition, the test automation process is related to the simulation of the environment in which the SUT must act, as well as stimuli provided by this environment. The works of [17], [18], [19] and [20] address this issues, suggesting ways to implement simulation, without however perform proper modeling of these environments. In addition, all these works propose solutions to a specific business in which the embedded systems are present, especially the automotive sector.