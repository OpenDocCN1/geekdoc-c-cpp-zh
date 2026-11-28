
The width of a tree is the largest number of nodes at the same level. Demonstrate correctness in a suitable driver program.

## 6. Tree Copy Constructor

Design and implement a copy constructor for the binary search tree created in the preceding programming challenges. Use a driver program to demonstrate correctness.

## 7. Tree Assignment Operator

Design and implement an overloaded assignment operator for the binary search tree created in the preceding programming challenges.

## 8. Employee Tree

Design an `EmployeeInfo` class that holds the following employee information:
- Employee ID Number: an integer
- Employee Name: a string

Implement a binary tree whose nodes hold an instance of the `EmployeeInfo` class. The nodes should be sorted on the Employee ID number.

Test the binary tree by inserting nodes with the following information.

| Employee ID Number | Name |
|---|---|
| 1021 | John Williams |
| 1057 | Bill Witherspoon |
| 2487 | Jennifer Twain |
| 3769 | Sophia Lancaster |
| 1017 | Debbie Reece |
| 1275 | George McMullen |
| 1899 | Ashley Smith |
| 4218 | Josh Plemmons |

Your program should allow the user to enter an ID number, then search the tree for the number. If the number is found, it should display the employee's name. If the node is not found, it should display a message indicating so.

## 9. Cousins

Building on Program 19-5, write a function that takes a pointer to a `Person` object and produces a list of that person's cousins.

## Nonprintable ASCII Characters

| Dec | Hex | Oct | Name of Character |
|---|---|---|---|
| 0 | 0 | 0 | NULL |
| 1 | 1 | 1 | SOH |
| 2 | 2 | 2 | STX |
| 3 | 3 | 3 | ETX |
| 4 | 4 | 4 | EOT |
| 5 | 5 | 5 | ENQ |
| 6 | 6 | 6 | ACK |
| 7 | 7 | 7 | BEL |
| 8 | 8 | 10 | BS |
| 9 | 9 | 11 | HT |
| 10 | a | 12 | LF |
| 11 | b | 13 | VT |
| 12 | c | 14 | FF |
| 13 | d | 15 | CR |
| 14 | e | 16 | SO |
| 15 | f | 17 | SI |
| 16 | 10 | 20 | DLE |
| 17 | 11 | 21 | DC1 |
| 18 | 12 | 22 | DC2 |
| 19 | 13 | 23 | DC3 |
| 20 | 14 | 24 | DC4 |
| 21 | 15 | 25 | NAK |
| 22 | 16 | 26 | SYN |
| 23 | 17 | 27 | ETB |
| 24 | 18 | 30 | CAN |
| 25 | 19 | 31 | EM |
| 26 | 1a | 32 | SUB |
| 27 | 1b | 33 | ESC |
| 28 | 1c | 34 | FS |
| 29 | 1d | 35 | GS |
| 30 | 1e | 36 | RS |
| 31 | 1f | 37 | US |
| 127 | 7f | 177 | DEL |

## Printable ASCII Characters

| Dec | Hex | Oct | Character |
|---|---|---|---|
| 32 | 20 | 40 | (Space) |
| 33 | 21 | 41 | ! |
| 34 | 22 | 42 | " |
| 35 | 23 | 43 | # |
| 36 | 24 | 44 | $ |
| 37 | 25 | 45 | % |
| 38 | 26 | 46 | & |
| 39 | 27 | 47 | ' |
| 40 | 28 | 50 | ( |
| 41 | 29 | 51 | ) |
| 42 | 2a | 52 | * |
| 43 | 2b | 53 | + |
| 44 | 2c | 54 | , |
| 45 | 2d | 55 | - |
| 46 | 2e | 56 | . |
| 47 | 2f | 57 | / |
| 48 | 30 | 60 | 0 |
| 49 | 31 | 61 | 1 |
| 50 | 32 | 62 | 2 |
| 51 | 33 | 63 | 3 |
| 52 | 34 | 64 | 4 |
| 53 | 35 | 65 | 5 |
| 54 | 36 | 66 | 6 |
| 55 | 37 | 67 | 7 |
| 56 | 38 | 70 | 8 |
| 57 | 39 | 71 | 9 |
| 58 | 3a | 72 | : |
| 59 | 3b | 73 | ; |
| 60 | 3c | 74 | < |
| 61 | 3d | 75 | = |
| 62 | 3e | 76 | > |
| 63 | 3f | 77 | ? |
| 64 | 40 | 100 | @ |

## Printable ASCII Characters

| Dec | Hex | Oct | Character |
|---|---|---|---|
| 65 | 41 | 101 | A |
| 66 | 42 | 102 | B |
| 67 | 43 | 103 | C |
| 68 | 44 | 104 | D |
| 69 | 45 | 105 | E |
| 70 | 46 | 106 | F |
| 71 | 47 | 107 | G |
| 72 | 48 | 110 | H |
| 73 | 49 | 111 | I |
| 74 | 4a | 112 | J |
| 75 | 4b | 113 | K |
| 76 | 4c | 114 | L |
| 77 | 4d | 115 | M |
| 78 | 4e | 116 | N |
| 79 | 4f | 117 | O |
| 80 | 50 | 120 | P |
| 81 | 51 | 121 | Q |
| 82 | 52 | 122 | R |
| 83 | 53 | 123 | S |
| 84 | 54 | 124 | T |
| 85 | 55 | 125 | U |
| 86 | 56 | 126 | V |
| 87 | 57 | 127 | W |
| 88 | 58 | 130 | X |
| 89 | 59 | 131 | Y |
| 90 | 5a | 132 | Z |
| 91 | 5b | 133 | [ |
| 92 | 5c | 134 | \\ |
| 93 | 5d | 135 | ] |
| 94 | 5e | 136 | ^ |
| 95 | 5f | 137 | _ |
| 96 | 60 | 140 | ` |
| 97 | 61 | 141 | a |
| 98 | 62 | 142 | b |
| 99 | 63 | 143 | c |
| 100 | 64 | 144 | d |
| 101 | 65 | 145 | e |
| 102 | 66 | 146 | f |
| 103 | 67 | 147 | g |
| 104 | 68 | 150 | h |
| 105 | 69 | 151 | i |
| 106 | 6a | 152 | j |
| 107 | 6b | 153 | k |
| 108 | 6c | 154 | l |
| 109 | 6d | 155 | m |
| 110 | 6e | 156 | n |
| 111 | 6f | 157 | o |
| 112 | 70 | 160 | p |
| 113 | 71 | 161 | q |
| 114 | 72 | 162 | r |
| 115 | 73 | 163 | s |
| 116 | 74 | 164 | t |
| 117 | 75 | 165 | u |
| 118 | 76 | 166 | v |
| 119 | 77 | 167 | w |
| 120 | 78 | 170 | x |

## Printable ASCII Characters

| Dec | Hex | Oct | Character |
|---|---|---|---|
| 121 | 79 | 171 | y |
| 122 | 7a | 172 | z |
| 123 | 7b | 173 | { |
| 124 | 7c | 174 | \| |
| 125 | 7d | 175 | } |
| 126 | 7e | 176 | ~ |

## Extended ASCII Characters

| Dec | Hex | Oct | Character |
|---|---|---|---|
| 128 | 80 | 200 | Ç |
| 129 | 81 | 201 | ü |
| 130 | 82 | 202 | é |
| 131 | 83 | 203 | â |
| 132 | 84 | 204 | ä |
| 133 | 85 | 205 | à |
| 134 | 86 | 206 | å |
| 135 | 87 | 207 | ç |
| 136 | 88 | 210 | ê |
| 137 | 89 | 211 | ë |
| 138 | 8a | 212 | è |
| 139 | 8b | 213 | ï |
| 140 | 8c | 214 | î |
| 141 | 8d | 215 | ì |
| 142 | 8e | 216 | Ä |
| 143 | 8f | 217 | Å |
| 144 | 90 | 220 | É |
| 145 | 91 | 221 | æ |
| 146 | 92 | 222 | Æ |
| 147 | 93 | 223 | ô |
| 148 | 94 | 224 | ö |
| 149 | 95 | 225 | ò |
| 150 | 96 | 226 | û |
| 151 | 97 | 227 | ù |
| 152 | 98 | 230 | ÿ |
| 153 | 99 | 231 | Ö |
| 154 | 9a | 232 | Ü |
| 155 | 9b | 233 | ¢ |
| 156 | 9c | 234 | £ |
| 157 | 9d | 235 | ¥ |
| 158 | 9e | 236 | ₧ |
| 159 | 9f | 237 | ƒ |
| 160 | a0 | 240 | á |
| 161 | a1 | 241 | í |
| 162 | a2 | 242 | ó |
| 163 | a3 | 243 | ú |
| 164 | a4 | 244 | ñ |
| 165 | a5 | 245 | Ñ |
| 166 | a6 | 246 | ª |
| 167 | a7 | 247 | º |
| 168 | a8 | 250 | ¿ |
| 169 | a9 | 251 | ® |
| 170 | aa | 252 | ¬ |
| 171 | ab | 253 | ½ |

## Extended ASCII Characters

| Dec | Hex | Oct | Character |
|---|---|---|---|
| 172 | ac | 254 | ¨ |
| 173 | ad | 255 | i |
| 174 | ae | 256 | » |
| 175 | af | 257 | ½ |
| 176 | b0 | 260 | ∞ |
| 177 | b1 | 261 | ± |
| 178 | b2 | 262 | ≤ |
| 179 | b3 | 263 | ≥ |
| 180 | b4 | 264 | ¥ |
| 181 | b5 | 265 | µ |
| 182 | b6 | 266 | ∂ |
| 183 | b7 | 267 | Σ |
| 184 | b8 | 270 | Π |
| 185 | b9 | 271 | π |
| 186 | ba | 272 | ∫ |
| 187 | bb | 273 | ª |
| 188 | bc | 274 | º |
| 189 | bd | 275 | Ω |
| 190 | be | 276 | æ |
| 191 | bf | 277 | ø |
| 192 | c0 | 300 | ¿ |
| 193 | c1 | 301 | ¡ |
| 194 | c2 | 302 | ¬ |
| 195 | c3 | 303 | √ |
| 196 | c4 | 304 | ƒ |
| 197 | c5 | 305 | ≈ |
| 198 | c6 | 306 | Δ |
| 199 | c7 | 307 | « |
| 200 | c8 | 310 | » |
| 201 | c9 | 311 | ... |
| 202 | ca | 312 | À |
| 203 | cb | 313 | Ã |
| 204 | cc | 314 | Õ |
| 205 | cd | 315 | Œ |
| 206 | ce | 316 | Æ |
| 207 | cf | 317 | ¢ |
| 208 | d0 | 320 | — |
| 209 | d1 | 321 | “ |
| 210 | d2 | 322 | ” |
| 211 | d3 | 323 | ‘ |
| 212 | d4 | 324 | ’ |
| 213 | d5 | 325 | , |

## Extended ASCII Characters

| Dec | Hex | Oct | Character |
|---|---|---|---|
| 214 | d6 | 326 | ÷ |
| 215 | d7 | 327 | ◊ |
| 216 | d8 | 328 | ÿ |
| 217 | d9 | 331 | Ÿ |
| 218 | da | 332 | / |
| 219 | db | 333 | ‹ |
| 220 | dc | 334 | ‹ |
| 221 | dd | 335 | › |
| 222 | de | 336 | fi |
| 223 | df | 337 | fl |
| 224 | e0 | 340 | ‡ |
| 225 | e1 | 341 | · |
| 226 | e2 | 342 | ‚ |
| 227 | e3 | 343 | „ |
| 228 | e4 | 344 | ‰ |
| 229 | e5 | 345 | Â |
| 230 | e6 | 346 | Ê |
| 231 | e7 | 347 | Á |
| 232 | e8 | 350 | Ê |
| 233 | e9 | 351 | Ë |
| 234 | ea | 352 | Ì |
| 235 | eb | 353 | Í |
| 236 | ec | 354 | Î |
| 237 | ed | 355 | Ï |
| 238 | ee | 356 | Ò |
| 239 | ef | 357 | Ó |
| 240 | f0 | 360 |  |
| 241 | f1 | 361 | Ô |
| 242 | f2 | 362 | Û |
| 243 | f3 | 363 | Ù |
| 244 | f4 | 364 | Ü |
| 245 | f5 | 365 | ı |
| 246 | f6 | 366 | ˆ |
| 247 | f7 | 367 | ˜ |
| 248 | f8 | 370 | — |
| 249 | f9 | 371 | ˜ |
| 250 | fa | 372 | . |
| 251 | fb | 373 | , |
| 252 | fc | 374 | ÿ |
| 253 | fd | 375 | ¥ |
| 254 | fe | 376 | ª |
| 255 | ff | 377 | º |

## Operator Precedence and Associativity

The operators are shown in order of precedence, from highest to lowest.

| Operator | Associativity |
| :--- | :--- |
| :: | unary: left to right<br>binary: right to left |
| () [] -> . | left to right |
| ++ - + - ! ~ (type) * & sizeof | right to left |
| * / % | left to right |
| + - | left to right |
| << >> | left to right |
| < <= > >= | left to right |
| == != | left to right |
| & | left to right |
| ^ | left to right |
| \| | left to right |
| && | left to right |
| \|\| | left to right |
| ?: | right to left |
| = += -= *= /= %= &= ^= \|= | right to left |
| , | left to right |
