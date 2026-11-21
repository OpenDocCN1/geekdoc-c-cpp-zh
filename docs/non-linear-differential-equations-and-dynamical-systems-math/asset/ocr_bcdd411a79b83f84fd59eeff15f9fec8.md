# 3.8.11 Unsymmetric Non-Homogeneous Integrating Factor

As an example of an integrating factor that depends on both variables (unlike subsection 3.8.6 and is neither symmetric (subsections 3.8.8–3.8.9) nor homogeneous (subsection 3.8.10), consider the differential (3.211a) that is inexact for \(a \neq b\) and has an integrating factor (3.211b):

\(0 = ay\,dx + bx\,dy: \qquad \lambda = x^{a-1}y^{b-1}, \qquad (3.211a, b)\)

as follows from their product (3.212a):

\(0 = \lambda(ay\,dx + bx\,dy) = ax^{a-1}y^b\,dx + bx^ay^{b-1}dy = d(x^ay^b): \quad x^ay^b = C, \qquad (3.212a, b)\)

this proves that (3.212b) is the general integral of the inexact differential (3.211a). Replacing \((a, b)\) by \((\alpha, \beta)\), it follows that the inexact differential (3.213a) has integrating factor (3.213b) leading to the general integral (3.213c):

\(0 = \alpha y\,dx + \beta x\,dy, \quad \mu = x^{\alpha-1}y^{\beta-1}, \quad x^\alpha y^\beta = C. \qquad (3.213a-c)\)

The ratio of the integrating factors (3.213b; 3.211b) is (3.214a):

\(\frac{\mu}{\lambda} = x^{\alpha-a}y^{\beta-b}: \quad 0 = (ay\,dx + bx\,dy) + x^{\alpha-a}y^{\beta-b}(\alpha y\,dx + \beta x\,dy), \qquad (3.214a, b)\)

implying that the inexact differential (3.214b) has integrating factor (3.211b) because their product is an exact differential:

\(0 = \lambda\left[(ay\,dx + bx\,dy) + x^{\alpha-a}y^{\beta-b}(\alpha y\,dx + \beta x\,dy)\right] = x^{a-1}y^{b-1}(\alpha y\,dx + bx\,dy) + x^{\alpha-1}y^{\beta-1}(\alpha y\,dx + \beta x\,dy) = d(x^\alpha y^\beta + x^ay^b). \qquad (3.215)\)

It has been proved that the inexact differential (3.214b) has integrating factor (3.211b) leading to the general integral:

\(C = x^\alpha y^\beta + x^ay^b. \qquad (3.216)\)

The integrating factor (3.211b) is: (i) symmetric if \(a = b\); (ii) homogeneous if \(a - 1 = 1 - b\) or \(a + b = 2\); and (iii) both (i) and (ii) if \(a = 1 = b\) in which case the integrating factor is unity, and is not needed because the differential is exact. In the case (i), that includes (iii), the condition (3.217a) leads in (3.211a) to an exact differential (3.217b), whose solution (3.217c):

\(a = b: \quad 0 = a(y\,dx + x\,dy) = d(axy), \quad xy = C, \qquad (3.217a-c)\)