![](bbox=[0.31, 0.1, 0.68, 0.36])

# Figure 8.1: Usage relations in the layered architecture of scientific simulation software.

Note that an analysis algorithm is appropriate not only for the specific model in question but for at least a whole sub-class of models in the respective mathematical modeling framework. Therefore, the analysis algorithm can be implemented independently of any concrete model and can be arranged in a way that the model component makes use of the algorithm component but not the other way around.

If additional scientific effects are to be included in the simulation, they can usually be interpreted as extensions to a base model. If, for example, sea ice is supposed to be included in an ocean model, it can be represented as a layer over the entire sea surface which may contain ice of variable thickness [279]. This layer then influence certain processes which are modeled in the basic fluid dynamics equations.

Such model extensions introduce higher levels of abstraction and can be implemented atop the existing base model, which remains independent of the extension components. In this way, multiple model extensions can be stacked on top of each other, which leads to a layered software architecture as depicted in Figure 8.1.

Alexander and Easterbrook [279] demonstrated that it is not only theoretically possible to employ the multi-layered architecture pattern in the engineering of scientific software but that is actually used by existing simulation software. For this purpose, they analyze the software architecture of eight global climate models that represent both ocean and atmosphere.

Regarding the boundaries between the different components of the climate models, Alexander and Easterbrook point out that they “represent both natu-