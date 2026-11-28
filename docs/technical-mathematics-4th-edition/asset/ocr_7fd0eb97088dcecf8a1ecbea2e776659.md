+   41. Electronics If \( V = 115e^{-0.2145j} \) V and \( Z = 2.5e^{0.5793j} \Omega \), find \( I \), given that \( V = IZ \).

+   42. Electronics If \( V_R = 35.1e^{1.3826j} \) V and \( I = 0.78e^{0.3826j} \) A, find \( R \), given that \( V_R = IR \).

+   43. Electronics If \( V = 122.4e^{0.2551j} \) V and \( I = 36e^{-0.8189j} \) A, find \( Z \), given that \( V = IZ \).

+   44. Electronics If \( V_L = 119.7e^{0.7254j} \) V and \( I = 4.2e^{0.1246j} \) A, find \( X_L \).

# [ IN YOUR WORDS ]

+   45. Describe how to change a complex number in rectangular form to its equivalent complex number in exponential form.

+   46. Describe how to change a complex number in exponential form to its equivalent complex number in rectangular form.

# 14.5 OPERATIONS IN POLAR FORM; DEMOIVRE'S FORMULA

Multiplication, division, and powers of complex numbers are easily performed when the numbers are written in exponential form. They are just as easily performed when the numbers are in polar form. Remember the relationship between the exponential and polar forms.

```
re^{j\theta} = r(\cos \theta + j \sin \theta)
```

# MULTIPLICATION

Again, we will let \( z_1 = r_1 e^{j\theta_1} \) and \( z_2 = r_2 e^{j\theta_2} \) be two complex numbers. We know that

```
z_1 z_2 = r_1 r_2 e^{j(\theta_1 + \theta_2)}
```

so in polar form, this would be

```
r_1(\cos \theta_1 + j \sin \theta_1) \cdot r_2(\cos \theta_2 + j \sin \theta_2) = r_1 r_2 [\cos(\theta_1 + \theta_2) + j \sin(\theta_1 + \theta_2)]
```

Using the alternative way of writing the polar form of a complex number, we have

```
r_1 \angle \theta_1 \cdot r_2 \angle \theta_2 = r_1 r_2 \angle \theta_1 + \theta_2
```

Notice that the angles do not have to be written in radians. Angles can be in either degrees or radians.

# PRODUCT OF TWO COMPLEX NUMBERS

The product of two complex numbers \( z_1 = r_1 \cos \theta_1 = r_1 / \angle \theta_1 = r_1 e^{j\theta_1} \) and \( z_2 = r_2 \cos \theta_2 = r_2 / \angle \theta_2 = r_2 e^{j\theta_2} \) is

```
z_1 z_2 = (r_1 \cos \theta_1)(r_2 \cos \theta_2) = r_1 r_2 \cos(\theta_1 + \theta_2)
= r_1 / \angle \theta_1 \cdot r_2 / \angle \theta_2 = r_1 r_2 / \angle \theta_1 + \theta_2
= r_1 r_2 e^{j(\theta_1 + \theta_2)}
```