# Chapter 14

# Bits and Boolean variables

> Everything should be made as simple as possible,
> but not simpler.
> 
> Albert Einstein.

In this chapter we introduce the operators acting on a single bit of a word. On the one hand, we discuss the operators AND, OR, XOR and NOT, and we clarify the difference between these *binary operators* and the logical ones (that are discussed in Section 3.3.2). On the other hand, we introduce the *shift operators* (`shift`) and we learn how to create "masks" to select parts of a word.

We discuss how the basic operators of elementary algebra can be easily built by only using binary operators. We define simple *cellular automatons* in a single spatial dimension. We explain why we introduce these models based on binary variables, and we discuss their implementation in C by means of binary operators. We generalize these models to a two-dimensional space and introduce John Conway *game of life*.

# 14.1 Single bit operators

The bit operators allow us to look at a word as a sequence of bits. In C, words are composed of 8, 16, 32, 64 or more bits, i.e., of binary variables which can take two possible values. In what follows we almost always chose to indicate these values with, respectively, 0 and 1. However, as we have already discussed a few times, in other contexts it can be useful