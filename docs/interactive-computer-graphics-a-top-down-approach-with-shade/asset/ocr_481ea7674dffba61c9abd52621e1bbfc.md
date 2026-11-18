```
R = \begin{bmatrix} \cos \psi & -\sin \psi & 0 & 0 \\ \sin \psi & \cos \psi & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} \cos \phi & 0 & \sin \phi & 0 \\ 0 & 1 & 0 & 0 \\ -\sin \phi & 0 & \cos \phi & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}
```

```
\begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & \cos \theta & -\sin \theta & 0 \\ 0 & \sin \theta & \cos \theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}
```

```
\approx \begin{bmatrix} 1 & -\psi & \phi & 0 \\ \psi & 1 & -\theta & 0 \\ -\phi & \theta & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} .
```

# 3.14 QUATERNIONS

Quaternions are an extension of complex numbers that provide an alternative method for describing and manipulating rotations. Although less intuitive than our original approach, quaternions provide advantages for animation and hardware implementation of rotation.

# 3.14.1 Complex Numbers and Quaternions

In two dimensions, the use of complex numbers to represent operations such as rotation is well known to most students of engineering and science. For example, suppose that we let i denote the pure imaginary number such that i² = -1. Recalling Euler's identity,

```
e^{i\theta} = \cos \theta + i \sin \theta ,
```

we can write the polar representation of a complex number c as

```
c = a + ib = re^{i\theta} ,
```

where r = \sqrt{a^2 + b^2} and \theta = \tan^{-1} b/a .

If we rotate c about the origin by \phi to c', then we can find c' using a rotation matrix, or we can use the polar representation to write

```
c' = re^{i(\theta+\phi)} = re^{i\theta}e^{i\phi} .
```

Thus, e^{i\phi} is a rotation operator in the complex plane and provides an alternative to using transformations that may prove more efficient in practice.