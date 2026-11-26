# # The golden section myth

In ancient times, the golden section was considered to be a special length. Introduced around 300 BC by Euclid, the idea that the golden ratio were a special number soon spread. This idea was strengthened by the Italian mathematician Luca Pacioli (1445-1517) who ascribed the golden ratio a magic dimension. Pacioli's Divina proportione, illustrated by Leonardo da Vinci, stated that the golden ratio is present in nature in the proportions of the human body and in the finest work of arts made by man, such as the Parthenon, the Egyptian pyramids and some paintings. In this way, the idea was spread that the human mind possessed a mechanism producing pleasure upon seeing elements in golden ratio. In particular, a rectangle whose base and height had a golden ratio was considered to be the utmost perfection. In the XIX century, the psychologist Gustav Theodor Fechner (1801-1887) performed several experiments to verify this theory, confirming it. Successive studies, though, revealed (at least) partial inconsistency of this thesis. In particular, several articles of a volume of the journal Empirical Studies of the Arts [VV. AA. (1997)], published in 1997, fully dedicated to the golden section, show how the human eye prefers rectangles of proportions close, but not equal to the golden ratio. The myth has often been kept alive by the fact that it is easy to find, in any work of art, the ratio one desires. We basically just need to choose the measurement points in an appropriate way.

# ## Hands on 18.1 - Searching with non constant w

![](bbox=[0.13, 0.72, 0.28, 0.77])

When deriving the value of w, we assumed w' = w, i.e., that the value of w is constant during the search. It is interesting to consider what happens when this hypothesis is no longer valid. Consider initially a generic value for w0 and compute the values of wn based on the equation (18.2):

```
$$w_n = \frac{1 - 2w_{n-1}}{1 - w_{n-1}}$$
```

Note that, if from this equation we get that $w_n > 1/2$, we need to assign $w_n$ the value $(1 - w_n)$, as it is the latter value which corresponds to the distance between the internal point and its closest endpoint.