+   - It is often possible for different sequences of the same set of statements to have the same effect. However, the dependencies between statements will not be affected by any differences in ordering and comparisons based on a dependency graph will be able to find duplicates.<sup>[784]</sup>

+   - Other studies have used similarity measures based on the abstract syntax tree,<sup>[101]</sup> software metrics,<sup>[921]</sup> and the visible source (after white space and comments had been removed).<sup>[377]</sup>

Analysis of programs, that have been developed over a period of time, shows that they contain a surprisingly large amount of duplicate code, and that the percentage of clone functions stays approximately the same over multiple releases of a product (6–8% over 6 product releases as the number of function grew from 170,00 to 206,000<sup>[932]</sup>).

Not all applications are made up of a single program. For large applications it can be worthwhile to have a number of smaller programs, each performing a specific function. Once the decision is made to have separate programs there is the real possibility that source code will be cut-and-pasted between different programs, rather than a common set of library functions created.

A study by Tonella, Antoniol, Fiuemt, and Calzolaio<sup>[1386]</sup> describes an application containing 4.7 M lines of code making up 402 programs (there were that many functions called main) linking against 815 compiled translation units (libraries). A metric taxonomy<sup>[921]</sup> was used to detect function clones. Out 7,277 functions; 1,016 had the same name and metric values, 609 had different names but the same metric values, and 621 functions differed by a single metric. No results were given for how many functions were actually removed from the complete application suite. They were under considerable time pressure which meant it was not possible to consider all function clones.

A study by Roy and Cordy<sup>[1203]</sup> found that 2.5% of function definitions had a body that was identical (modulo white space and comments) with one appearing in another function (representing 1.1% of a project’s lines of code).

Use of functions invariably causes developers to consider efficiency issues. The efficiency issues associated with the call/return overhead is discussed elsewhere as are the issue of passing parameters versus using global objects.

# ## Usage

A study of over 3,000 C functions by Harrold, Jones, and Rothermel<sup>[555]</sup> found that the size of a functions control dependency graph was linear in the number of statements (the theoretical worst-case is quadratic in the number of statements).

A study by Neamtiu, Foster, and Hicks<sup>[1015]</sup> of the release history of a number of large C programs, over 3-4 years (and a total of 43 updated releases), found that in 81% of releases one or more existing function definitions had their argument signature changed, while one or more function definitions had their return type changed in 42% of releases and one or more function definitions had their name changed in 49% of releases.<sup>[1014]</sup>

Table 1821.3: Static count of number of functions and uncalled functions in SPECINT95. Adapted from Cheng.<sup>[224]</sup>

| Benchmark | Lines of Code | Number of Functions | Uncalled Functions | Benchmark | Lines of Code | Number of Functions | Uncalled Functions |
|---|---|---|---|---|---|---|---|
| 008.espresso | 14,838 | 361 | 46 | 126.gcc | 205,583 | 2,019 | 187 |
| 022.eqntott | 12,053 | 62 | 2 | 130.li | 75,597 | 357 | 1 |
| 072.sc | 8,639 | 179 | 8 | 132.jpeg | 29,290 | 477 | 16 |
| 085.cc1 | 90,857 | 1,452 | 51 | 134.perl | 26,874 | 276 | 13 |
| 124.m88ksim | 19,092 | 252 | 13 | 147.vortex | 67,205 | 923 | 295 |

How many instructions are executed, on average, in a function definition? It will depend on the characteristics of the translator and host processor (see Table 1821.4).