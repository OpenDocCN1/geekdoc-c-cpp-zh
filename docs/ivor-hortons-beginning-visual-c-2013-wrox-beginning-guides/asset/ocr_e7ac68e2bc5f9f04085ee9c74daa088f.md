The first line specifies that the template parameter is T and the type T* between angle brackets following the template type name; CSamples, is the form for which this template specialization applies, i.e., any pointer type. Thus this specialization will be used if T is double* or CBox*. Here's a fragment that will use this specialization:

```
CBox boxes[] { CBox {8.0, 5.0, 2.0},
               CBox {5.0, 4.0, 6.0},
               CBox {4.0, 3.0, 3.0}
             };
CBox* pBoxes[] {boxes, boxes + 1, boxes + 2};
CSamples<CBox*> pBoxSamples { pBoxes, _countof(pBoxes) };
pBoxSamples.max()->showBox();
```

The first statement creates an array of CBox objects, and the second statement creates an array of pointers to these objects. pBoxSamples is an object of type CSamples<CBox*> that is constructed using the array of pointers. The last line will output the dimensions of the largest CBox object pointed to.

When a template has more than one parameter, you can define a partial specialization that allows one or more of the parameters to remain variable. Here's how a partial specialization of the CSamples<T, Size> template would look:

```
template<size_t Size>
class CSamples<CBox, Size>
{ // Code for a CBox version...
};
```

The type following the template keyword is still a variable and the types between the angled brackets following CSamples indicates that the first type parameter value for this specialization is fixed as CBox and the second is parameter Size and thus still variable.

# USING CLASSES

I've touched on most of the basic aspects of defining a class, so maybe it's time to look at how you might use a class to solve a problem. The problem has to be simple in order to keep this book down to a reasonable number of pages, so I'll consider problems in which we can use an extended version of the CBox class.

# The Idea of a Class Interface

The implementation of an extended CBox class should incorporate the notion of a class interface. You are going to provide a tool kit for anyone who wants to work with CBox objects, so you need to assemble a set of functions that represents the interface to the world of boxes. The interface will represent the only way to deal with CBox objects so it should provide everything one is likely to want to do with a CBox object, and be implemented as far as possible in a way that protects against misuse or accidental errors.

The first question that you need to consider in designing a class is the nature of the problem you intend to solve, and, from that, determine the kind of functionality you need in the class interface.