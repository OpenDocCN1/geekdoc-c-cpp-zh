by replacing words by numbers, but in many cases this is a weak labeling when the categorical features do not have an ordering of any sort (e.g. the type of grape used to make a wine).

We begin with a discussion of the general idea of an LDF, but at first we shall make two assumptions. First, that the two classes of data are linearly separable. Second, that our line of separation passes through the origin. Later in the section we will remove these assumptions.

**Definition 6.1** A linear discriminant function is a map $g : \mathbb{R}^d \rightarrow \mathbb{R}$ having the form

```
$g(x_1,x_2,\dots,x_d) = a_1 x_1 + a_2 x_2 + \cdots + a_d x_d, \quad \text{where } a_1, a_2, \dots, a_d \in \mathbb{R}.$
```

We can denote the LDF using shorthand vector notation as follows. Set $\vec{x} = [x_1, x_2, \dots, x_d]$ and $\vec{a} = [a_1, a_2, \dots, a_d]$, then

```
$g(\vec{x}) = \vec{a} \cdot \vec{x} = \vec{a}^T \vec{x}, \quad \text{viewing vectors as column matrices.}$
```

In Section 6.7, we equated the LDF with the separating line/plane/hyperplane, but in fact this is not so. The **hyperplane of separation** is in fact the equation $g(\vec{x}) = 0$. Let's focus on two and three dimensions so that we have a mental picture of what things look like.

**Example 6.11** In $\mathbb{R}^2$, $g(x, y) = ax + by$ and so the line of separation is $ax + by = 0$ or $y = -\frac{a}{b}x$ (see Figure 6.17).

**Example 6.12** In $\mathbb{R}^3$, $g(x, y, z) = ax + by + cz$ and so the plane of separation is $ax + by + cz = 0$ or $z = -\frac{c}{a}x - \frac{b}{a}y$ (see Figure 6.18).

Observe that the vector $\vec{a}$ is always normal to the separating line/plane/hyperplane, since $\vec{a} \cdot \vec{x} = 0$. Let's assume that $\vec{a}$ is pointing at the class $C_1$. Then any point in $C_1$ (viewed as a vector) makes an acute angle with $\vec{a}$, while any vector in $C_2$ makes an obtuse angle with $\vec{a}$. Indeed, since $\vec{a} \cdot \vec{x} = \|\vec{a}\| \|\vec{x}\| \cos \theta$ this is equivalent to saying for any $\vec{x}^* \in C_1 \cup C_2$,

```
If $g(\vec{x}^*) > 0$ then $\vec{x}^* \in C_1$, and
```

```
If $g(\vec{x}^*) < 0$ then $\vec{x}^* \in C_2$.
```

Figures 6.17 and 6.18 illustrate these comments as well. Now we would like a statement about our separating LDF which does not depend on what class we are in as