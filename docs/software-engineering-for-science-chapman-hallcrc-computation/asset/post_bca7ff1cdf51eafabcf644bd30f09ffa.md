
![](img/4b15c73ed864041fd1601b6ff3807ae0_209_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Chapter 8

### Evaluating Hierarchical Domain-Specific Languages for Computational Science: Applying the Sprat Approach to a Marine Ecosystem Model

Arne N. Johanson, Wilhelm Hasselbring, Andreas Oschlies, and Boris Worm

- 8.1 Motivation .................................................... 176
- 8.2 Adapting Domain-Specific Engineering Approaches for Computational Science .................... 177
- 8.3 The Sprat Approach: Hierarchies of Domain-Specific Languages .................... 179
- 8.3.1 The Architecture of Scientific Simulation Software .................... 179
- 8.3.2 Hierarchies of Domain-Specific Languages .................... 181
- 8.3.2.1 Foundations of DSL Hierarchies .................... 182
- 8.3.2.2 An Example Hierarchy .................... 183
- 8.3.3 Applying the Sprat Approach .................... 185
- 8.3.3.1 Separating Concerns .................... 186
- 8.3.3.2 Determining Suitable DSLs .................... 186
- 8.3.3.3 Development and Maintenance .................... 188
- 8.3.4 Preventing Accidental Complexity .................... 189
- 8.4 Case Study: Applying Sprat to the Engineering of a Coupled Marine Ecosystem Model .................... 190
- 8.4.1 The Sprat Marine Ecosystem Model .................... 190
- 8.4.2 The Sprat PDE DSL .................... 191
- 8.4.3 The Sprat Ecosystem DSL .................... 192
- 8.4.4 The Ansible Playbook DSL .................... 192
- 8.5 Case Study Evaluation .................... 193
- 8.5.1 Data Collection .................... 193
- 8.5.2 Analysis Procedure .................... 195
- 8.5.3 Results from the Expert Interviews .................... 195
- 8.5.3.1 Learning Material for DSLs .................... 195
- 8.5.3.2 Concrete Syntax: Prescribed vs. Flexible Program Structure .................... 196

In this chapter, we present a Model-Driven Software Engineering (MDSE) approach called Sprat, which adapts traditional software engineering practices in order to employ them in computational science. The approach is based on the hierarchical integration of so-called Domain-Specific Languages (DSLs) to facilitate the collaboration of scientists from different disciplines in the development of complex simulation software. We describe how multiple DSLs can be integrated to achieve a clear separation of concerns among the disciplines and how to apply Sprat during the different phases of the software life cycle.

To evaluate our approach, we discuss results from a case study in which Sprat has been utilized for the implementation of a coupled marine ecosystem model for spatially-explicit fish stock prediction. We report on the DSLs developed for this case study, how scientists benefit from them, and on lessons learned. In particular, we analyze the results from expert interviews conducted with both scientists and professional DSLs developers.

The remainder of this chapter is structured as follows: in Section 8.1, we motivate our research and point out a communication gap between software engineering and computational science. This gap makes it necessary to adapt software engineering techniques and methods for them to be adopted by scientists. Section 8.2 explains why Model-Driven Software Engineering (MDSE) approaches and Domain-Specific Languages (DSLs) are good starting points for such adaptations. In Section 8.3, we introduce our Sprat Approach and describe the case study we use for its evaluation in Section 8.4. We report on results from this case study in Section 8.5. Conclusions and lessons learned are given in Section 8.6.

### 8.1 Motivation

When software engineers started to examine the software development practice in computational science, they noticed a “wide chasm” [296] between how these two disciplines view software development. Faulk et al. [293] describe this chasm between the two subjects using an allegory which depicts computational science as an isolated island that has been colonized but then was left abandoned for decades:

> > “Returning visitors (software engineers) find the inhabitants (scientific programmers) apparently speaking the same language, but communication—and thus collaboration—is nearly impossible; the technologies, culture, and language semantics themselves have evolved and adapted to circumstances unknown to the original colonizers.”

The fact that these two cultures are “separated by a common language” created a communication gap that inhibits knowledge transfer between them. As a result, modern software engineering practices are rarely employed in computational science.

So far, the most promising attempt to bridge the gap between computational science and software engineering seems to be education via workshop-based training programs focusing on Ph.D. students, such as the ones organized by Wilson [318] and Messina [306]. While the education approach does address the skill gap that is central to the “software chasm,” education will not suffice alone: just exposing scientists to software engineering methods will not be enough because these methods often fail to consider the specific characteristics and constraints of scientific software development—i.e., the functioning of these methods is based on (often implicit) assumptions that are violated in the computational science context [288, 297]. We therefore conclude that—complementary to the education approach—we have to select suitable software engineering techniques and *adapt* them specifically to the needs of computational scientists.

### 8.2 Adapting Domain-Specific Engineering Approaches for Computational Science

The primary goal of scientists is *not* to create software, but to obtain novel scientific results. Software development is (just) a means to this end. At the same time, however, most scientists are very concerned about having full control over their applications and how they actually compute their results, which is why many prefer “older” programming languages with a relatively low level of abstraction from the underlying hardware (cf. [283, 288, 293, 310]).

Among the techniques and tools that software engineering has to offer, Model-Driven Software Engineering (MDSE) [284, 315] and especially Domain-Specific Languages (DSLs) [294] are promising starting points for addressing the needs of computational scientists.

MDSE uses *models* expressed in *modeling languages* as the primary artifact in every stage of the software life cycle (implying that models are also implementation artifacts). *Transformations* are employed to map a source model to a target artifact which can either be a model again (*model-to-model transformation*) or an arbitrary textual artifact like source code (*model-to-text transformation*).

The modeling languages utilized in the context of MDSE are so-called *Domain-specific Languages (DSLs)*. Like General-Purpose Languages (GPLs), such as C or Java, DSLs are programming languages. However, unlike GPLs, which are designed to be able to implement any program that can be computed with a Turing machine, DSLs limit their expressiveness to a particular application domain. By featuring high-level domain concepts that enable to model phenomena at the abstraction level of the domain and by providing a notation close to the target domain, DSLs can be very concise. The syntax of a DSL can be textual or graphical and DSL programs can be executed either by means of interpretation or through generation of source code in existing GPLs. A popular example of a textual DSL are regular expressions, which target the domain of text pattern matching and allow to model search patterns independently from any concrete matching engine implementation.

As with any other formal language, a DSL is defined by its concrete and abstract syntax as well as its static and execution semantics. While the concrete syntax defines the textual or graphical notation elements with which users of the DSL can express models, the abstract syntax of a DSL determines the entities of which concrete models can be comprised. These abstract model entities (abstract syntax) together with the constraints regarding their relationships (static semantics) can again be expressed as a model of all possible models of the DSL, which is therefore called the meta-model of the DSL.

Since DSLs are designed to express solutions at the abstraction level of the domain, they allow the scientists to care about what matters most to them: doing science without having to deal with technical, implementation-specific details. While they use high-level domain abstractions, they still stay in full control over their development process as it is them who directly implement their solutions in formal and executable (e.g., through generation) programming languages. Additionally, generation from a formal language into a low-level GPL permits to examine the generated code to trace what is actually computed.

DSLs can also help to reconcile the conflicting quality requirements of performance on the one hand and portability and maintainability on the other hand that are responsible for many of the difficulties experienced in scientific software development (cf. [288]). DSL source code is maintainable because it is often pre-structured and much easier to read than GPL code, which makes it almost self-documenting. This almost self-documenting nature of DSL source code and the fact that it can rely on an ideally well-tested generator for program translation ensure the reliability of scientific results based on the output of the software. Portability of DSL code is achieved by just replacing the generator for the language with one that targets another hardware platform. With DSLs, the high abstraction level does not have to result in performance losses because the domain-specificity first of all enables to apply—at compile time—domain-specific optimizations and greatly simplifies automatic parallelization.

In the way described above, DSLs integrated into a custom MDSE approach could help to improve the productivity of computational scientists and the quality of their software. A first indicator that supports this hypothesis can be found in the survey report of Prabhu et al. [308], who find that those
