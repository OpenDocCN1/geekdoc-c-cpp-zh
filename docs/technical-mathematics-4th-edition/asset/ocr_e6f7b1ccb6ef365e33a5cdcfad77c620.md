Why did we get a different answer? If you divide any number between 0° and 1,080° (or 0 and 6π) by 3, you find an angle between 0° and 360° (or between 0 and 2π). Now, 180°, 540°, and 900° all have the same terminal side. So, we could have written −1 as 1(cos 540° + j sin 540°) or as 1(cos 900° + j sin 900°). Let’s find the cube root of each of these numbers.

```
[1(cos 540° + j sin 540°)]^(1/3) = 1^(1/3)(cos(540°/3) + j sin(540°/3))
= 1(cos 180° + j sin 180°)
= −1
```

```
[1(cos 900° + j sin 900°)]^(1/3) = 1^(1/3)(cos(900°/3) + j sin(900°/3))
= 1(cos 300° + j sin 300°)
= 0.5000 − 0.8660j
```

We have found three different cube roots of −1. The first and last are conjugates of each other. We have also given an example of a process we can use to find all of the nth roots of a number, where n is a positive integer.

**ROOTS OF A COMPLEX NUMBER**

If z = r(cos θ + j sin θ), then the nth roots of z are given by the formula
w_k = ∛r [cos(θ/n + 360°·k/n) + j sin(θ/n + 360°·k/n)] (*)
where k = 0, 1, 2, ..., n − 1.

If θ is in radians, then substitute 2π for 360°.

# EXAMPLE 14.4.4

Find the five fifth roots of 32j.

SOLUTION The five fifth roots will be called w₀, w₁, w₂, w₃, and w₄. Using 32j = 32(cos 90° + j sin 90°) and applying formula (*), we obtain the following.

```
w₀ = ∛32 [cos(90°/5 + 360°·0/5) + j sin(90°/5 + 360°·0/5)]
= 2(cos 18° + j sin 18°)
≈ 1.9021 + 0.6180j
```

```
w₁ = ∛32 [cos(90°/5 + 360°·1/5) + j sin(90°/5 + 360°·1/5)]
= 2(cos 90° + j sin 90°)
= 2j
```