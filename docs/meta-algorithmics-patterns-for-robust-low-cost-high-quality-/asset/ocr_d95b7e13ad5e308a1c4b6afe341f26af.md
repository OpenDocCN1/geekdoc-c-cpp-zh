NLP clustering techniques benefit from the same approaches used in other areas of machine intelligence (Manning and Schütze, 2000). Expectation-maximization (EM) approaches are widely used, in spite of their sensitivity to initial conditions; inappropriate initial conditions often lead to local maxima. EM algorithms also converge more slowly than other methods, such as gradient methods. Fortunately, however, text categorization approaches are often constraint-rich, meaning good initial conditions and faster-converging methods are often warranted.

In this brief overview of SNLP, one final technique deserves some mention. The vector space model (VSM) is used extensively to compute the similarity of documents. The vector space itself is an $N$-dimensional space in which the occurrences of each of $N$ terms (e.g., terms in a query) are the values plotted along each axis for each of $D$ documents. The vector $\vec{d}$ is the line from origin to the term set for document $d$, while the vector $\vec{q}$ is the line from origin to the term set for query $q$. The dot product of $\vec{d}$ and $\vec{q}$, or $\vec{d} \bullet \vec{q}$, is given by

```
$$\vec{d} \bullet \vec{q} = \sum_{w=1}^N d_w q_w.$$
```

From this, the cosine between the query and the document is given by

```
$$\cos(\vec{d}, \vec{q}) = \frac{\vec{d} \bullet \vec{q}}{|\vec{d}||\vec{q}|} = \frac{\sum_{w=1}^N d_w q_w}{\sqrt{\sum_{w=1}^N d_w^2} \sqrt{\sum_{w=1}^N q_w^2}}.$$
```

Simple to implement, the cosine measure, or normalized correlation coefficient, is nevertheless powerful for information retrieval tasks. Sets of documents—and their subsections—can also be compared using the cosine measure, affording additional features for document categorization.

SNLP is highly amenable to parallel processing. Different documents—and different partitions of a document—can be analyzed in separate threads. Within these threads, further parallelism can be implemented; for example, word counts and language identification can be performed independently.

# 3.4.6 Surveillance

Borrowing from the previous section, it might be said that surveillance is a topic with a large normalized correlation coefficient with both the biometrics and image segmentation domains. While true, this does not limit the utility of exploring surveillance as a topic in its own right. Surveillance is used in this book in its general sense; that is, for monitoring. In all of the examples, the focus will be on image-based monitoring. Surveillance relies on multiple frames; that is, on video. In some ways, this is a 3D imaging approach, but in a different sense than, for example, 3D medical imaging. For the latter, 3D models of the imaged regions are obtained. With surveillance imaging, the individual images are usually 2D. The third dimension for surveillance is time, not the z-axis.

Surveillance consists of image capture, image processing and restoration, object segmentation, object identification, and object tracking. Image capture quality is dependent on the