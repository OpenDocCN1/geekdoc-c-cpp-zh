![](bbox=[0.112, 0.078, 0.895, 0.485])

Figure 6.13 Two classes projected onto two different lines.

Notice that in the figure on the top left the line of projection better separates the projected data into two separate distributions as opposed to the projection on the right. Our goal is to find the line of projection that “best” separates the two classes of projected data. Once we find the “best” separation, a line perpendicular to that line of projection will be our Fisher LDF. All this will become clear in Example 6.8. Let \(\vec{a}\) be a unit vector parallel to the line on which we project the data and \(\vec{\mu}_i\) be the mean of class \(C_i\) for \(i = 1, 2\) and \(\mu_i\) be the mean of projection \(P_i\) for \(i = 1, 2\). The projection \(x\) of any vector \(\vec{x}\) onto a line parallel to \(\vec{a}\) is defined by

\(x = comp_{\vec{a}}\vec{x} = \frac{\vec{a} \cdot \vec{x}}{|\vec{a}|} = \vec{a} \cdot \vec{x} = \vec{a}^T \vec{x}\).

We now define two measures on the two classes. Recall, our goal is the find the line which “best” separates the two classes \(C_1\) and \(C_2\).

+   (1.) **Scatter between two classes:** This will simply be the Euclidian distance between the two projected means, i.e.

\(|\mu_1 - \mu_2| = |\vec{a}^T \vec{\mu}_1 - \vec{a}^T \vec{\mu}_2| = |\vec{a}^T (\vec{\mu}_1 - \vec{\mu}_2)|\)

A line which “best” separates the classes should maximize this measure, or equiv-alently maximize