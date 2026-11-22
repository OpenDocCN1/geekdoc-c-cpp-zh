very bad performance for creation, destruction and copy of these pointers, as it must guarantee mutual exclusion for these operations.

Usually, you should, at design time, try to assign every dynamically allocated object to an owner, that is to another object that owns it. Only when such assignment is hard, as several objects tend to bounce the responsibility to destroy the object, it becomes expedient to use a reference-counted smart-pointer to handle such an object.

# The volatile modifier

**Define volatile only those variables that are changed asynchronously by hardware devices.**

The usage of the volatile modifier prevents the compiler to allocate a variable in a register, even for a short time. This guarantees that all the devices see the same variable, but slows down much the operations that access this variable.

volatile does **not** guarantee that other threads will see the same values, as it does not force the compiler to generate the necessary memory barrier and lock instructions. Therefore read and write accesses to a volatile value may be made out of order even on the same CPU (important in the case of interrupts and signals) and especially out of order across the memory cache and bus to other CPUs. You **must** use a proper thread or atomic memory API or write machine code to guarantee the proper order of operations for safe threading.