

{[y(θ), z(θ)],

θ]

({[y(θ)] ->
\left( e^{-\theta} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} \right) \left( e^{\theta} yo\theta hc - e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} \right)
Kdzf\theta hc + e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdzf\theta hc -
e^{\theta} Kdz\theta hc + e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdz\theta hc -
e^{\theta} rhc + e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} rhc + e^{\theta} yo rhc +
e^{\theta} Kdzf rhc - e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdzf rhc -
e^{\theta} Kdz\theta rhc + e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdz\theta rhc -
\frac{\theta(hc + rhc + Kd\theta hrc)}{rhc}
e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd\theta hrc +
e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd\theta hrc + e^{\theta} Kdyo
\frac{\theta(hc + rhc + Kd\theta hrc)}{rhc}
\theta hrc + e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdyo\theta hrc -
\frac{\theta(hc + rhc + Kd\theta hrc)}{rhc}
e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd^2 z\theta hrc +
e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd^2 z\theta hrc -
e^{\theta} Kd^2 yo\theta rhc + e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd^2
zo\theta hrc - e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdrhc^2 +
e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdrhc^2+
\frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd y \theta rhc^2 -
\frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd^2 \theta hc \tau hc^2 +
e^{\theta_+} \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd^2 \theta hc \tau hc^2 +
\frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd^2 yo \theta hc \tau hc^2)))) /
((1 + Kdrhc)(\theta hc + \tau hc + Kd\theta h\tau hc)).
z[\theta] ->
\left( e^{-\theta} \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} \right) \left( -e \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} zf \theta hc + \right. \
e^{\theta_+} \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} zf \theta hc + e \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} \
zo \theta hc - \frac{e}{\tau hc} zf \tau hc + \
e^{\theta_+} \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} zf \tau hc + e \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} \
zo \tau hc - \frac{e}{\tau hc} \theta hc \tau hc + \
e^{\theta_+} \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} \theta hc \tau hc - e^\theta yo \theta hc \tau hc + \
\frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} yo \theta hc \tau hc - \
\frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd zf \theta hc \tau hc + \
e^{\theta_+} \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd zf \theta hc \tau hc + e^\theta Kd zo \
\theta hc \tau hc + e \frac{\theta(\theta hc + \tau hc + Kd\theta h\tau hc)}{\tau hc} Kd zo \theta hc \tau hc +
e^\theta rhc^2 - e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} rhc^2 - e^\theta yorhc^2 + e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} yorhc^2 - e^\theta Kdzfrhc^2 + e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kdzfrhc^2 + e^\theta Kdzorhc^2 - e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd\theta hrc^2 + e^{\theta_+} \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd\theta hrc^2 - \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd e^\theta Kdyo\theta hrc^2 + e \frac{\theta(hc + rhc + Kd\theta hrc)}{rhc} Kd yo\theta hrc^2 + e^\theta Kdz^2 yo\theta hrc^2)) / ((1 + Kd rhc)(\theta hc + rhc + Kd\theta hrc)))

y[θ] 和 z[θ] 的解冗长且复杂。它们被包含在两组花括号 {{ ... }} 中。为了尝试简化这些表达式，我们将把方程包装在 FullSimplify 中，并将它们包装在 Flatten 中以删除括号。

```
Clear[Kd, zf, yo, zo, θhc, rhc, rsc, y, z, θ]
```

```
sol = Flatten[
FullSimplify[
DSolve[
{y'[θ]==(1 - y[θ]) - (y[θ] - Kd * z[θ]),
z'[θ]==(-zf - z[θ]) + (y[θ] - Kd * z[θ]),
y[0] == yo, z[0] == zo,
{y[θ], z[θ]},
θ]]]
```

{ y[θ] -> ( e^{-\theta(2 + \theta hc(\frac{1}{rhc} + \frac{Kd}{rsc}))} ( e^{\theta + \theta hc(\frac{1}{rhc} + \frac{Kd}{rsc})} Kd((-1 + yo) rhc + (-zf + zo) rsc)(Kd\theta hrc^2 + (\theta hc + rhc) rsc) + e^\theta rsc(Kd(yo - Kdz)\theta hc
\tau hc + (-\tau hc + Kdzf\tau hc + yo(\theta hc + \tau hc) - Kdzo(\theta hc + \tau hc))rsc) +\ne^{\theta(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))}(Kdrhc + rsc)(\tau hrsc + Kd\theta hrhc + zf\tau hc)))\ /
((Kdrhc + rsc)(Kd\theta h \tau hc + (\theta hc + \tau hc)rsc)),

z[\theta] ->\n(e^{-\theta(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))}(e^{\theta+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc})}((-1+yo)\tau hc + (-zf+zo)\tau sc)\n(Kd\theta h\tau hc + (\theta hc + \tau hc)rsc) + e^{\theta(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))}(Kdrhc + rsc)(\theta h\tau hc + zf(\theta hc +\n\tau hc)rsc) + e^{\theta}rhc(Kd(-yo + Kdzo)\theta h\tau hc + (\tau hc - Kdzf\tau hc - yo(\theta hc + \tau hc) +\nKdzo (\theta hc + \tau hc))rsc)) / ((Kdrhc + rsc)(Kd\theta h\tau hc + (\theta hc + \tau hc)rsc)),

y[\theta] ->\n(e^{-\theta(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))}\n(e^{\theta+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc})}Kd((-1+yo)\tau hc\n\tau sc)(Kd\theta h\tau hc + (\theta hc + \tau hc)\tau sc) +\ne^{\theta}\tau sc(Kd(yo - Kdz)\theta h\tau hc +\n(- \tau hc + Kdzf\tau hc + yo(\theta hc + \tau hc) -\nKdzo(\theta hc + \tau hc))rsc) +\ne^{\theta}(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))(Kdrhc + \tau sc)
(\tau hrsc + Kd\theta h\tau hc + zf\tau hc))) /\n((Kdrhc + \tau sc)(Kd\theta h\tau hc + (\theta hc + \tau hc)\tau sc)),

z[\theta] ->\n(e^{-\theta(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))}\n(e^{\theta+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc})}\n((-1+yo)\tau hc + (-zf+zo)\tau sc)
(Kd\theta h\tau hc + (\theta hc + \tau hc)rsc) +\ne^{\theta}(2+\theta hc(\frac{1}{\tau hc} + \frac{Kd}{rsc}))(Kdrhc + rsc)
(\theta h\tau hc + zf(\theta hc + \tau hc)\tau sc) +\ne^{\theta}\tau hc(Kd(-yo + Kdzo)\theta h\tau hc +\n(\tau hc - Kdzf\tau hc - yo(\theta hc + \tau hc) +\nKdzo(\theta hc + \tau hc))rsc))) /\n((Kdrhc + rsc)(Kd\theta h\tau hc + (\theta hc + \tau hc)rsc))

```
{ y[θ] → ( e^(-θ(2+θh(hc(1/rhc + Kd/rsc)))) 
( e^(θ+θh(hc(1/rhc + Kd/rsc)) Kd((-1 + yo)rhc + (-zf + zo) 
rsc)(Kdθrhc + (θhc + rsc)rsc) + 
e^θrsc(Kd(yo - Kdzo)θhc hc + 
(-rhc + Kdzf rhc + yo(θhc + rhc) - 
Kdzo(θhc + rhc))rsc) + 
e^(θ(2+θh(hc(1/rhc + Kd/rsc)))) (Kdrhc + rsc) 
(rhrcse + Kdθhc(rhc + zf θrsc))) 
((Kd rhc + rsc)(Kd θhc rhc + (θhc + rhc)rsc)), 
z[θ] → ( ( e^(-θ(2+θh(hc(1/rhc + Kd/rsc)))) 
( e^(θ+θh(hc(1/rhc + Kd/rsc)) ((-1 + yo)rhc + (-zf + zo) 
rsc)(Kdθrhc + (θhc + rhc)rsc) + 
e^(θ(2+θh(hc(1/rhc + Kd/rsc)))) (Kdrhc + rsc) 
(θhc rhc + zf(θhc + rhc)rsc) + 
e^θrsc(Kd(-yo + Kdzo)θhc rhc + 
(rhc - Kdzf rhc - yo(θhc + rhc) + 
Kdzo(θhc + rhc))rsc)) / ((Kdrhc + rsc)(Kdθhc rhc + (θhc + rhc)rsc)))
```

y[θ] 和 z[θ] 的表达式现在更简单了，并非简单，它们位于一组花括号 {{ ... }} 内。接下来，我们将使用 "sol" 中的两个表达式来创建两个新函数名 yy[x] 和 zz[x]，以便我们可以测试解的真实性。为此，我们将把两个函数放回微分方程中，并用 Simplify 包装它们。如果它们一致，两个方程的左边和右边将相等，逻辑结果将为 True：

```
yy[x_] := sol[[1,2]]

zz[x_] := sol[[2,2]]

Simplify [ ∂yy(θ)/∂θ = (1 - yy(θ)) - θhc(yy(θ) - Kdzz(θ)) / rhc ]

Simplify [ ∂zz(θ)/∂θ = θhc(yy(θ) - Kdzz(θ)) / rsc + (zf - zz(θ)) ]
```

True

True

在两种情况下，逻辑结果均为 True。因此，这些被验证为两个方程的解。我们现在可能会想知道这两个函数当 \(\theta \longrightarrow \infty\) 时会演变成什么。我们可以通过对两个表达式求极限来确定这一点：

## Limit[yy[θ], θ -> ∞]

## Limit[zz[θ], θ -> ∞]

```
ConditionalExpression[ [rhc rsc + Kd θhc(rhc + zf rsc)] / [Kd θhc rhc + (θhc + rhc) rsc],
((-1 + yo)rhc + (-zf + zo)rsc) / Kd(yo - Kdzo) θhc rhc + ((-1 + yo)rhc + (-zf + zo)rsc) / Kd(yo - Kdzo) θhc rhc
Kdzo(θhc + rhc) Kd(yo θhc rhc + zf rsc) ∈ R && θhc ≠ 0 && rhc ≠ 0 && θhc ≠ 0 && θhc ≠ 0 &&
0 && θhc(Kd rhc + rsc)(Kd θhc rhc + θhc rsc + 2 rhc rsc) > 0 && rhc rsc(Kd θhc rhc +
θhc rsc + 2 rhc rsc) > 0 && Kd^2 θhc^2 rhc^2 + 2 Kd θhc^2 rhc rsc + 3 Kd θhc rhc^2 rsc +
θhc^2 rsc^2 + 3 θhc rhc rsc^2 + 2 rhc^2 rsc^2 > 0]
```

```
ConditionalExpression[ [θhc rhc + zf(θhc + rhc) rsc] / [Kd θhc rhc + (θhc + rhc) rsc],
((-1 + yo)rhc + (-zf + zo)rsc) / zf(θhc + rhc) rsc Kd(-yo + Kdzo) θhc rhc + (rhc -
Kd zf rhc - yo(θhc + rhc) + Kd zo(θhc + rhc) rsc) ∈ R && θhc ≠ 0 && rhc ≠ 0 &&
0 && θhc ≠ 0 && θhc ≠ 0 && θhc ≠ 0 && θhc ≠ 0 && (rhc - Kd θhc rhc + zf rsc)(Kd θhc rhc +
(θhc + rhc) rsc) > 0 && θhc rhc > 0 && θhc rhc > 0 && θhc rhc > 0 && θhc rhc > 0 &&
θhc rhc > 0 && θhc rhc > 0 && θhc rhc > 0 && θhc rhc > 0 && θhc rhc > 0]
```

我们学到的是：在长约简时间下，这些表达式会大大简化，并且取决于单元 1 中的保持时间 θhc 以及相位之间传递的特征时间 rhc。

```
yy[∞] == [rhc rsc + Kd θhc(rhc + zf rsc)] / [Kd θhc rhc + (θhc + rhc) rsc] ≡ dimensionless

zz[∞] == [θhc rhc + zf(θhc + rhc) rsc] / [Kd θhc rhc + (θhc + rhc) rsc] ≡ dimensionless
```

我们还可以回过头来检查这些长时解在稳态下的情况，即求解当两个导数都等于零时的两个方程。请记住，当
