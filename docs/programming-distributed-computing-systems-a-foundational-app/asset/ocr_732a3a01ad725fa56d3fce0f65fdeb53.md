```
Cell c = new Cell("Hello" at (args[0], args[1]);

standardOutput <- print( "Initial Value:" ) @
c <- get( ) @ standardOutput <- println( token ) @
c <- set("World") @
standardOutput <- print( "New Value:" ) @
c <- get( ) @ standardOutput <- println( token ) @
c <- migrate(args[2]) @
c <- set("New World") @
standardOutput <- print( "New Value at New Location:" ) @
c <- get( ) @ standardOutput <- println( token );
}
}
```

# 9.5 Discussion and Further Reading

The SALSA programming language (Varela and Agha, 2001) is the result of studying how to introduce a well-founded model of concurrency, the actor model, to an object-oriented programming audience. SALSA's run-time system is the result of studying how to develop worldwide computing systems using distributed and mobile actors over the Internet. SALSA was created by Carlos Varela and Gul Agha between 1998 and 2001 (Varela, 1998; Varela and Agha, 1998, 2001; Varela, 2001).

The operational semantics of SALSA in chapter 9 has followed closely the structure of chapter 4. The key difference is the use of a sequential non-shared-memory subset of Java for modeling individual actor computation instead of the call-by-value \(\lambda\)-calculus. We have abstracted over many details in the full SALSA language, inherited from Java, including syntax and semantics for arrays, interfaces, inheritance, typing, and polymorphism. We have also skipped discussion on nonessential message properties and mobile actor garbage collection. We refer the reader to Varela et al. (2007) for a more detailed explanation of the language's capabilities and more thorough examples.

The SALSA programming language and framework have enabled research on several distributed computing areas. We refer interested readers to related publications on advanced topics, including decentralized naming services (Tolman and Varela, 2005), distributed systems visualization (Desell et al., 2004), adaptive systems through dynamic reconfiguration (Desell et al., 2004; Maghraoui et al., 2006), distributed and mobile garbage collection (Wang and Varela, 2006), applications malleability (Desell et al., 2006; Maghraoui et al., 2007; Desell et al., 2007), and fault-tolerant distributed computing (Field and Varela, 2005; Boodman, 2008). SALSA has also been used as a basis for developing applications in computational physics and astronomy (Wang et al., 2006; Desell et al., 2007, 2008a,b; Cole et al., 2008).