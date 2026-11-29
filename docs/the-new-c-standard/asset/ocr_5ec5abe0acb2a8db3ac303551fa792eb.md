# Commentary

The C preprocessor model is one where the incoming preprocessing tokens are processed and then output. It is not intended that the preprocessor have to hold on to all preprocessing tokens it has processed, until the end of the source file is reached.

```
1 #define F(a) a
2 #define FUNC(a) (a+1)
3
4
5 void f(void)
6 {
7 /*
8 * The preprocessor works successively through the input without
9 backing up through previous processed preprocessing tokens.
10 */
11 }
12 F(FUNC) FUNC (3); /* final token sequence is FUNC(3+1) */
13 }
```

This rule allows implementations to mark preprocessing tokens with a single bit (this bit is often referred to using the term *blue paint*, after the marking ink used by engineers, by members of the C committee), indicating that they are no longer available for replacement.

# Example

```
1 #define A A B C
2 #define B B C A
3 #define C C A B
4
5
6 A
7 /*
8 * Using the notation:
9 * X<== the result of expanding X.
10 * lowercase an identifier that has been 'painted blue'.
11 * simplify
12 * expand
13 * paint
14 * rescan
15 */
16 simplify A={ A B C }
17 expand A={ A B C }
18 rescan A={ A B C }
19 paint A={ A B C }
20 rescan A={ A B C }
21 paint A={ A B C }
22 rescan A={ A B C }
23 paint A={ A B C }
24 rescan A={ A B C }
25 paint A={ A B C }
26 rescan A={ A B C }
27 paint A={ A B C }
28 rescan A={ A B C }
29 paint A={ A B C }
30 simplify A={ A B C }
31 Final tokens output:
32 A B C A B C A B C A
33 */
```

The resulting completely macro-replaced preprocessing token sequence is not processed as a preprocessing directive even if it resembles one, but all pragmas unary operator expressions within it are then processed as specified in 6.10.9 below.