members of the structure object yourcar also start pointing to the strings located at the memory locations 4000 and 6000, respectively. This is shown in the figure below:

![](bbox=[0.13, 0.14, 0.93, 0.3])

As the corresponding members of the structure objects mycar and yourcar point to the same memory locations (i.e. same strings), the changes made in the strings through yourcar.make and yourcar.model will also be available through mycar.make and mycar.model.

# 39. Compilation error 'Illegal structure operation in function main'

# Explanation:

The use of the equality operators on the structures is not allowed. Hence, the expression mycar==yourcar is erroneous and leads to a compilation error.

Backward Reference: Refer Section 9.2.3.1.5 for more details.

# 40. We own different types of cars

# Explanation:

Suppose the structure objects mycar and yourcar get allocated at the memory locations 2000 and 6400, respectively. The members of these structure objects point to the string literals as shown in the figure given below:

![](bbox=[0.13, 0.63, 0.93, 0.86])

The sub-expression mycar.make==yourcar.make compares the value 4000 with 8000 and hence evaluates to false. Similarly, the sub-expression mycar.model==yourcar.model also evaluates to false. Thus, the if expression evaluates to false and the printf statement present in the else body gets executed.