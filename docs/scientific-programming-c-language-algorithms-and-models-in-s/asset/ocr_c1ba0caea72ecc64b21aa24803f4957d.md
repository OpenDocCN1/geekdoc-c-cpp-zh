# Chapter 6

# Pointers

> «Would you tell me, please,
> which way I ought to go from here?»
> «That depends a good deal
> on where you want to get to»
> said the Cat
> 
> Lewis Carroll, Alice in Wonderland (1865).

Throughout the previous chapters we often talked about memory locations occupied by a variable or an array. In this chapter we discuss how to access these memory locations and change their content in a program. In other words, we introduce the concept of a pointer in the C language and discuss how to use it when programming.

# 6.1 Pointers and pointed variables

Imagine the memory allocated to a program to be a series of post office boxes. Each box is identified by a progressive number marked on the door. We assume that initially all boxes are empty. Each box can contain an object (a parcel, a letter). The addressee of the object is associated to the box by means of a list, informing, for example, that Mr. Smith's object is in box 137. To access an object we do not need to open the preceding 136 boxes. Rather, we immediately go to box 137, open it and collect its content. The boxes represent the memory locations, the names on the list represent the variables of a program and the objects in the boxes their