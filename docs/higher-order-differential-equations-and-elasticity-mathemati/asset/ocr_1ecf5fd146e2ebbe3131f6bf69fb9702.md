∂₁₂ζ = 0 for the deflection (6.402b). The transformation (6.403a, b) is similar to (6.380a, b) with a scaling factor ρ_G to render it dimensionless. The transformation (6.380a, b) was used (subsection 6.6.4) together with (6.379b) to determine the Green function in an unbounded membrane; the Green function can be used (Chapter III.7) to specify the deflection under arbitrary loading (subsection 6.6.7).

# 6.6.7 Deflection by Arbitrary Loads for an Unbounded Membrane

The linear deflection of an elastic membrane under uniform anisotropic stresses due to an arbitrary loading as a function of position (6.370b) ≡ (6.407a) is specified (problem 246) by an anisotropic Poisson equation (6.407a) involving the anisotropic Laplace operator that is: (i) linear, so the principle of superposition (subsection III.7.6.2) holds and the solution is found by an arbitrary function (III.7.77b) ≡ (6.407a) is given by the integration after multiplication by the Green function (III.7.78b) ≡ (6.407b):

```
T₁₁ ∂₁₁ζ + T₂₂ ∂₂₂ + 2 T₁₂ ∂₁₂ζ = -f(x₁, x₂); (6.407a)
```

```
ζ(x₁, x₂) = - ∬_D G(x₁ - y₁, x₂ - y₂) f(y₁, y₂) dy₁ dy₂; (6.407b)
```

and (ii) is self-adjoint (subsection III.7.8.5), so the principle of reciprocity (subsection III.7.6.3) holds and the Green function depends only on the difference of positions x - y, and (6.407b) ≡ (III.7.36) is a **convolution integral** (section III.7.4). The boundary condition is replaced by an asymptotic condition in the case of the Green function for an infinite membrane with: (i) unequal normal stress (6.384d):

```
4π ζ(x₁, x₂) = - ∫_{-∞}^{∞} ∫_{-∞}^{∞} f(y₁, y₂) log [ (x₁ - y₁)² / T₁₁ + (x₂ - y₂)² / T₂₂ ] dy₁ dy₂ ; (6.408)
```

and (ii) arbitrary stresses including shears taken in the principal stress coordinate system (6.382b):

```
4π ζ(x₁, x₂) = - ∫_{-∞}^{∞} ∫_{-∞}^{∞} f(y₁, y₂) dy₁ dy₂
log { [ (x₁ - y₁) cos φ̄ - (x₂ - y₂) sin φ̄ / T₁₁(φ̄) ]² + [ (x₁ - y₁) sin φ̄ + (x₂ - y₂) cos φ̄ / T₂₂(φ̄) ]² } . (6.409)
```

The asymptotic scaling of the deflection at large distance is determined by the evaluation of the integral (6.409), of which (6.408) is the particular case φ̄ = 0 without shear: (i) the integral is finite for bounded loads in a compact region; and (ii) for loads in an unbounded region the integral (6.409) must converge for finite displacements.