# **Algorithm 0.1 Predictive Sequence Learning (PSL)**

```
Require: \(\psi = (e_1 e_2 \dots e_T)\) where \(T\) denotes the length of the training set
Require: \(\hat{\alpha}\) is the precision constant, see text
1: let \(t \leftarrow 1\)
2: let \(\eta = (e_1, e_2, \dots, e_t)\)
3: let \(C \leftarrow \varnothing\)
4: let \(\hat{E}\) as Eq. 9
5: let \(\hat{E}_{(t+1)} < \hat{\alpha}\) then
6: let \(h_{new} = CreateHypothesis(\eta, C)\) as defined by Algorithm 0.2
7: \(C_{(h_{new})} \leftarrow 1\)
8: end if
9: Update confidences \(C(h)\) as defined by Equation 4
10: set \(t = t + 1\)
11: if \(t < T\) then
12: goto 2
13: end if
```

# **Algorithm 0.2 CreateHypothesis**

```
Require: \(\eta = (e_1, e_2, \dots, e_t)\)
Require: \(C : h \rightarrow [0, 1]\)
Require: \(\alpha\) as defined by Eq. 3
1: let \(\hat{M}(h)\) as Eq. 8
2: let \(\hat{M} = \int_{[h]} E^{\hat{\alpha}}(e_{t+1}) \geq \hat{\alpha} \wedge \hat{M}(h) > 0 \}\) where \(\hat{\alpha}\) is the precision constant, see Section 2.3
3: if \(\hat{M} = \varnothing\) then
4: let \(E^*\) be a new membership function with center \(e_t\) and base \(\epsilon\)
5: return \(h_{new} : (Y_t \in E^*) \Rightarrow Y_{t+1} \text{ is } \hat{E}\)
6: else
7: let \(\hat{h} \in \hat{M}\)
8: if \(C(\hat{h}) = 1\) then
9: return null
10: else
11: let \(E^*\) be a new membership function with center \(e_{t-|\hat{h}|}\) and base \(\epsilon\)
12: return \(h_{new} : (Y_{t-|\hat{h}|} \text{ is } E^*, Y_{t-|\hat{h}|+1} \text{ is } E^{\hat{E}}_{|\hat{h}|-1}, \dots Y_t \text{ is } E^{\hat{E}}_0) \Rightarrow Y_{t+1} \text{ is } \hat{E}\)
13: end if
14: end if
```