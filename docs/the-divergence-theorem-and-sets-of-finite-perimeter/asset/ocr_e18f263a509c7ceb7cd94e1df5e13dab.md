There is an $L^1$ negligible set $N \subset \mathbb{R}$ such that $|\{f=t\}|=0$ and $g'(t)$ exists for each $t\in\mathbb{R}-N$. Fix $t\in\mathbb{R}-N$, and for $h>0$ define

$$\varphi_h(s):=\begin{cases}0 & \text{if } s\le t,\\1 & \text{if } s\ge t+h,\\(s-t)/h & \text{if } t<s<t+h.\end{cases}$$

Choose $v\in C_c^1(\Omega;\mathbb{R}^n)$ with $\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le 1$. Since $\varphi_h\circ f\in Lip(\Omega)$ and $t\in\mathbb{R}-N$, integrating by parts gives

$$\int_\Omega (\varphi_h\circ f)\,\mathrm{div}\,v=-\int_\Omega (\varphi_h'\circ f)Df\cdot v=-\frac{1}{h}\int_{\{t<f<t+h\}}Df\cdot v\le \frac{1}{h}\int_{\{t\le f<t+h\}}|Df|=\frac{g(t+h)-g(t)}{h}$$

for all $h>0$. Letting $h\to 0$, we obtain

$$\begin{aligned}g'(t)&\ge \lim_{h\to 0}\int_\Omega (\varphi_h\circ f)\,\mathrm{div}\,v\\&=\lim_{h\to 0}\int_{\{t<f<t+h\}}\frac{f-t}{h}\,\mathrm{div}\,v+\lim_{h\to 0}\int_{\{f\ge t+h\}}\mathrm{div}\,v\\&\ge -\lim_{h\to 0}\int_{\{t<f<t+h\}}|\mathrm{div}\,v|+\int_{\{f\ge t\}}\mathrm{div}\,v=\int_{\{f>t\}}\mathrm{div}\,v.\end{aligned}$$

As $v$ is arbitrary $g'(t)\ge \mathbf{V}(\{f>t\},\Omega)$ for each $t\in\mathbb{R}-N$. By this and $(*)$,

$$\int_\Omega \mathbf{V}(\{f>t\},\Omega)\,dt\le \int_\Omega g'(t)\,dt\le \mathbf{V}(f,\Omega).$$

Case 2. Let $f\in L^1_{\mathrm{loc}}(\Omega)$. By Theorem 5.6.3, there is a sequence $\{f_k\}$ in $C^\infty(\Omega)$ such that

$$\lim \|f_k-f\|_{L^1(\Omega)}=0\quad\text{and}\quad\lim \|Df_k\|(\Omega)=\mathbf{V}(f,\Omega).\qquad (**)$$

If $t$ lies between the values $f_k(x)$ and $f(x)$, then

$$|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|=1;$$

otherwise $|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|=0$. Hence

$$\int_\Omega |\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dt=|f_k(x)-f(x)|,$$

and for $k=1,2,\ldots$, Fubini's theorem yields

$$\begin{aligned}\int_\Omega |f_k(x)-f(x)|\,dx&=\int_\Omega\left(\int_{\mathbb{R}}|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dt\right)dx\\&=\int_{\mathbb{R}}\left(\int_\Omega |\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dx\right)dt.\end{aligned}$$