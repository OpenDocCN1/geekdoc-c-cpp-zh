egy uses the next.free.reg inherited attribute to manage registers r1 .. rk as an expression evaluation stack. To calculate the value of (a + b) x (c - (d / e)), for example, we would generate the following:

```
r1 := a --- push a
r2 := b --- push b
r1 := r1 + r2 --- add
r2 := c --- push c
r3 := d --- push d
r4 := e --- push e
r3 := r3 / r4 --- divide
r2 := r2 - r3 --- subtract
r1 := r1 x r2 --- multiply
```

Allocation of the next register occurs in the production id : expr -> epsilon, where we use expr.next.free.reg to index into reg.names, the array of temporary register names, and in macro handle.op, where we increment next.free.reg to make this register unavailable during evaluation of the right-hand operand. There is no need to "pop" the "register stack" explicitly; this happens automatically when the attribute evaluator returns to a parent node and uses the parent's (unmodified) next.free.reg attribute. In our example grammar, left-hand operands are the only constructs that tie up a register during evaluation of anything else. In a more complete grammar, other long-term uses of registers would probably occur in constructs like for loops (for the step size, index, and bound).

In a particularly complicated fragment of code it is possible to run out of architectural registers. In this case we must spill one or more registers to memory. Our naive register allocator pushes a register onto the program's subroutine call stack, reuses the register for another purpose, and then pops the saved value back into the register before it is needed again. In effect, architectural registers hold the top k elements of an expression evaluation stack of effectively unlimited size.

It should be emphasized that our register allocation algorithm, while correct, makes very poor use of machine resources. We have made no attempt to reorganize expressions to minimize the number of registers used, or to keep commonly used variables in registers over extended periods of time (avoiding loads and stores). If we were generating medium-level intermediate code, instead of target code, we would employ virtual registers, rather than architectural ones, and would allocate a new one every time we needed it, never reusing one to hold a different value. Mapping of virtual registers to architectural registers would occur much later in the compilation process.

# EXAMPLE 15.8 GCD program target code

Target code for the GCD program appears in Figure 15.7. The first few lines are generated during symbol table traversal, prior to attribute evaluation. Attribute program.name might be passed to the assembler, to tell it the name of the file into which to place the runnable program. A real compiler would probably also generate assembler directives to embed symbol-table information in the target program. As in Figure 1.7, the quality of our code is very poor. We will investigate