For \(-1 < x \le 1\), the rasp is defined by the function

\(f(x) = x\)

Since the rasp is periodic of period 2, it also satisfies

\(f(x+2) = f(x)\)

These two conditions uniquely determine the rasp for all x.

You also know where to buy computer chips that produce “pure tones.” A pure tone is a sound that consists of a single note. Mathematically, pure tones are described by sine (or cosine) functions. For example, the function \(q(x) = 2 \sin 3\pi x\) produces the wave graphed in Figure 6.7. The maximum height (amplitude) of this wave is 2, which is the coefficient multiplying the sine function. The wave has three complete cycles between \(-1\) and \(1\). In general, a function of the form

\(q_n(x) = \sin n\pi x\) (6.35)

describes a wave with amplitude 1, having \(n\) cycles between \(-1\) and \(1\).

To build your synthesizer, you buy a chip that produces the pure tones described by the functions \(q(x)\) in equation (6.35) for \(1 \le i \le 4\). Your idea is to use this chip to produce four pure tones, each with a different amplitude. You then mix these tones to produce a sound that, hopefully, at least approximates the sound of a rasp. In physical terms, your problem is determining what amplitudes would best imitate the rasp.

![](bbox=[0.25, 0.55, 0.75, 0.88])

FIGURE 6.7 A “pure” tone.