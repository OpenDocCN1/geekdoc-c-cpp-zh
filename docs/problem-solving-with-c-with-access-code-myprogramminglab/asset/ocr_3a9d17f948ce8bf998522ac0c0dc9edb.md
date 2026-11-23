![](bbox=[0.075, 0.035, 0.215, 0.165])

> If somebody there chanced to be
> Who loved me in a manner true
> My heart would point him out to me
> And I would point him out to you.
> 
> GILBERT AND SULLIVAN, Ruddigore

# INTRODUCTION

A linked list is a list constructed using pointers. A linked list is not fixed in size, but can grow and shrink while your program is running. This chapter shows you how to define and manipulate linked lists, which will serve to introduce you to a new way of using pointers.

# PREREQUISITES

This chapter uses material from Chapters 2 through 12.

# 13.1 NODES AND LINKED LISTS

Useful dynamic variables are seldom of a simple type such as int or double, but are normally of some complex type such as an array, struct, or class type. You saw that dynamic variables of an array type can be useful. Dynamic variables of a struct or class type can also be useful, but in a different way. Dynamic variables that are either structs or classes normally have one or more member variables that are pointer variables which connect them to other dynamic variables. For example, one such structure, which happens to contain a shopping list, is diagrammed in Display 13.1.

# Nodes

A structure like the one shown in Display 13.1 consists of items that we have drawn as boxes connected by arrows. The boxes are called nodes and the arrows represent pointers. Each of the nodes in Display 13.1 contains a string, an integer, and a pointer that can point to other nodes of the same type. Note that pointers point to the entire node, not to the individual items (such as 10 or "roils") that are inside the node.

Nodes are implemented in C++ as structs or classes. For example, the struct type definition for a node of the type shown in Display 13.1, along with the type definition for a pointer to such nodes, can be as follows:

```
struct ListNode
{
    string item;
```