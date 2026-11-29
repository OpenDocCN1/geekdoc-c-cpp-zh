# Blocks and procedures (2)

In Chapter 6 we saw a big-step semantics of the language **Bip**, which extends **Bims** with blocks and procedures. In this chapter we present a small-step semantics of **Bip**. This semantics extends that of **Bims** given in Section 4.3, more precisely the small-step semantics of statements given in Table 4.4. Again, we shall consider how the various choices of scope rules can be captured.

# 10.1 Run-time stacks

As before, we shall assume the environment-store model introduced in Section 6.2. The set of variable environments is given by

```
EnvV = Var ∪ {next} → Loc.
```

The set of stores is defined by

```
Sto = Loc → ℤ.
```

As in Chapter 6 the definition of procedure environments will depend on our choice of scope rules. We shall return to this later.

An important change is due to the fact that configurations in a small-step semantics represent intermediate states in the execution of a statement.

Where transitions in the big-step semantics of Chapter 6 were of the form

```
env, envp + (S, sto) → sto′
```

and where a transition described the execution of an entire statement, we must now describe the individual execution steps. A single step may be a procedure call or the beginning of a block and may therefore involve new, temporary bindings. In other words, transitions should now have the form

```
⟨S, bindings⟩ ⟣ ⟨S′, new bindings⟩.
```