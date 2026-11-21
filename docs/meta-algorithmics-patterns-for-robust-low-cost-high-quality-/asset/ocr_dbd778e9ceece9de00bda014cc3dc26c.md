# # First-Order Meta-algorithmics and Their Applications

> > Just because we don’t understand doesn’t mean that the explanation doesn’t exist.
> > —Madeleine L’Engle

# ## 7.1 Introduction

Chapter 6 introduced the design patterns that form the basis of meta-algorithmic systems. This chapter provides applications of the first five patterns, collectively called the “first-order meta-algorithms.” These patterns include the simplest possible means of combining two or more generators: using serial application (Sequential Try and Try pattern), using simple substitution (Constrained Substitute) or using voting (Voting and Weighted Voting pattern). The other two first-order patterns (Predictive Select and Tessellation and Recombination), however, are more elaborate, and require at least some domain expertise since one (Predictive Select) requires de-aggregating the input space into a useful set of classes, and the other (Tessellation and Recombination) requires de-aggregating the data itself during the tessellation operation. The Tessellation and Recombination approach also usually requires domain expertise, which will be discussed in this chapter for the document understanding domain.

The first-order meta-algorithms are pivotal, as they are the building blocks of many second- and third-order meta-algorithms. This chapter provides first-order meta-algorithm system architecture examples for the following types of intelligent systems: the four primary domains of (1) document understanding, (2) image understanding, (3) biometrics, and (4) security printing; and three additional domains of (1) medical signal processing, (2) medical imaging, and (3) natural language processing (NLP).

# ## 7.2 First-Order Meta-algorithmics and the “Black Box”

One of the primary reasons for adopting a meta-algorithmic approach to intelligent system architecture is the huge convenience offered by being able to treat a (usually very complicated) large algorithm, system, or intelligence engine (collectively called generators) as a “black box.”