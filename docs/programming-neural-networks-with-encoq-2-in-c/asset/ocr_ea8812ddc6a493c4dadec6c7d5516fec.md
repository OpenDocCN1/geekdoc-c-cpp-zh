to a specific input field. Such an output field is considered synthetic. Synthetic fields will be discussed later in this section.

Encog currently supports two types of output fields. Grouped fields are grouped together with other output fields. The values of the members of the group influence each other. Non-grouped fields act independently. In this section you will learn about both grouped and nongrouped fields. We will begin with field groups.

# Understanding Field Groups

Several of the output fields supported by Encog can belong to field groups. A field group is a collection of objects associated with a group object. Any group object must be of a class that implements the IFieldGroup interface. Grouped fields do not act independently. The other grouped fields affect the value of a single field in a group.

# Using OutputFieldMultiplicative

The OutputFieldMultiplicative object implements a grouped field that makes use of multiplicative normalization. Because multiplicative normalization is grouped, the values of the individual grouped fields will influence each other. The following code shows three different output fields being set up with multiplicative normalization.

```
MultiplicativeGroup group = new MultiplicativeGroup();
norm.AddOutputField(new OutputFieldMultiplicative(group,a));
norm.AddOutputField(new OutputFieldMultiplicative(group,b));
norm.AddOutputField(new OutputFieldMultiplicative(group,c));
```

The multiplicative normalization algorithm ensures that all grouped fields are between the range of -1 and +1. Further, it ensures that their vector length is defined as one. The vector length is the square root of a sum of squares, as shown in Equation 6.3.

# Equation 6.3: Calculating Vector Length for Multiplicative Normalization

![](bbox=[0.05, 0.83, 0.2, 0.92])