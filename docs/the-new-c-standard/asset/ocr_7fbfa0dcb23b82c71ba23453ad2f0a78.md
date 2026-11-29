```
#define BASE_COST 23         /* Production tooling costs.    */
                             */
extern int widgets_in_product;

int sum_widget_costs(void)    /* Return how much this will cost. */
{
  int num_widgets;            /* A local count of widgets.    */
  int total_cost;             /* Running total of the costs.    */
                             /* This is the value returned.    */
widgets_in_product--;        /* Subtract one to make it zero-based. */

total_cost=BASE_COST;        /* A startup cost cannot be avoided. */
  if (widgets_in_product != 0) /* make sure we have something to do. */
  { /* ... */ }
}
```

By drawing attention to itself, this form of blocked commenting has taken attention away from the declarations and statements. Comments have the lowest attention priority and their presentation needs to reflect this fact. Strakert[1331] discusses visual effect issues in more detail.

# Spoken comments

Support for spoken comments made by a developer as code is being written (i.e., treating source as multimedia that includes an audio component) has not moved out of the research investigation environment. Zhao[1546] discusses the issues involved in automatically processing spoken comments (e.g., locating where the topic of conversation changes and which code is being referred to by a comment).

# Example

```
extern int *ptr;
void f(void)
{
  int loc = 4 /*ptr; /* Blah blah. /*/;
}
```

# Usage

While over 30% of the characters in this book's benchmark programs (see Table 770.3) are contained within comments, they only represent around 2% of the tokens. A study by Fluri et al[441] of the releases of three large Java programs over a 6 year period (on average) found three different patterns in the ratio number of comment lines to number of non-comment lines for each program.

A study of 1,050 randomly chosen comments from Linux, FreeBSD and OpenSolaris by Padioleau, Tan and Zhou[1499] found that 60% of comments were not modified since the file containing them was created. Comment contents were classified into a taxonomy whose larger groupings included: clarifying the usage and meaning of integers and integer macros (12%), specifying or emphasize particular code relationships (9%) and constraints expressible by existing annotation languages (6%).

A study of comments in C++ source by Etzkorn[407] found that 57% contained English sentences (i.e., could be automatically parsed by the tool used).

Table 933.1: Common formats of nonsentence style comments. Adapted from Etzkorn, Bowen, and Davis.[407]

| Style of Comment | Example |
| :--- | :--- |
| Item name—Definition Definition | MaxLength— Maximum CFG Depth. Maximum CFG Depth |
| Unattached prepositional phrase | To support scrolling text. |
| Value definitions | 0 = not selected, 1 = is selected. |
| Mathematical formulas | Can be Boolean expressions... |