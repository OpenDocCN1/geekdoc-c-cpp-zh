mon operations are available. You may very well have to look elsewhere for a detailed explanation, but that’s fine: now you have a clue as to what to look for. Also, this summary contains cross-references to tutorial material in the chapters. This appendix provides a compact overview of standard library facilities. Please do not try to memorize the information here; that’s not what it is for. On the contrary, this appendix is a tool that can save you from spurious memorization.

This is a place to look for useful facilities – instead of trying to invent them yourself. Everything in the standard library (and especially everything featured in this appendix) has been useful to large groups of people. A standard library facility is almost certainly better designed, better implemented, better documented, and more portable than anything you could design and implement in a hurry. So when you can, prefer a standard library facility over “home brew.” Doing so will also make your code easier for others to understand.

If you are a sensible person, you’ll find the sheer mass of facilities intimidating. Don’t worry: ignore what you don’t need. If you are a “details person,” you’ll find much missing. However, completeness is what the expert-level guides and your online documentation offer. In either case, you’ll find much that will seem mysterious, and possibly interesting. Explore some of it!

# B.1.1 Header files

The interfaces to standard library facilities are defined in headers. The list below contains a few headers that are not part of the C++ 1998 ISO standard, but that will be part of the next standard and are widely available. The latter ones are marked “C++0x,” and their use may require installation and/or use of a namespace different from std (e.g., tr1 or boost). Use this section to gain an overview of what is available and to help guess where a facility might be defined and described:

| Header | Description |
| :--- | :--- |
| `<algorithm>` | algorithms; sort(), find(), etc. (§B.5, §21.1) |
| `<array>` | fixed-sized array (C++0x) (§20.9) |
| `<bitset>` | array of bool (§25.5.2) |
| `<deque>` | double-ended queue |
| `<functional>` | function objects (§B.6.2) |
| `<iterator>` | iterators (§B.4.4) |
| `<list>` | doubly-linked list (§B.4, §20.4) |
| `<map>` | (key,value) map and multimap (§B.4, §21.6.1–3) |
| `<memory>` | allocators for containers |
| `<queue>` | queue and priority_queue |
| `<set>` | set and multiset (§B.4, §21.6.5) |