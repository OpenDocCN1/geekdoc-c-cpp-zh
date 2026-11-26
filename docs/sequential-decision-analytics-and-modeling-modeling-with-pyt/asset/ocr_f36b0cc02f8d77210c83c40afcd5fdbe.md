# Optimizing using a simulator

Alternatively, we might be using a simulator where we are going to run our search for \( N \) iterations, ending with \( x^N \). We are going to rename this final solution \( x^{\pi,N} \) to express the dependence on the stepsize policy \( \alpha^\pi(S^n) \).

Our final solution \( x^{\pi,N} \) is a random variable since it depends on the sequence \( W^1, \dots, W^n \). As before, we are going to let \( \omega \) represent a sample realization of \( W^1(\omega), \dots, W^n(\omega) \), and we write our solution as \( x^{\pi,N}(\omega) \) to indicate that this is the solution we obtained when we used the sample path \( \omega \).

Since we are using a simulator, we only care about the performance of the final solution (also called the *final reward*), which we write as
\( F(x^{\pi,N}, \widehat{W}) = p \min\{x^{\pi,N}, \widehat{W}\} - cx^{\pi,N}, \quad (3.6) \)

where \( \widehat{W} \) is a random variable that we use for testing the performance of \( x^{\pi,N} \).

This means we have two random variables in our objective function given in (3.6). For a single set of realizations of \( W^1(\omega), \dots, W^n(\omega) \), we get a solution \( x^{\pi,N}(\omega) \). Now let \( \psi \) be a sample realization of \( \widehat{W} \). So, if we have a sample realization of the solution \( x^{\pi,N}(\omega) \), and a sample realization of our testing variable \( \widehat{W}(\psi) \), our performance would be
\( F(x^{\pi,N}(\omega), \widehat{W}(\psi)) = p \min\{x^{\pi,N}(\omega), \widehat{W}(\psi)\} - cx^{\pi,N}(\omega). \quad (3.7) \)

What we really want to do is to take averages over the possible realizations of both \( x^{\pi,N}(\omega) \) and \( \widehat{W}(\psi) \), which we can write using
\( \overline{F}^\pi = \frac{1}{N} \frac{1}{M} \sum_{\omega=1}^N \sum_{\psi=1}^M p \min\{x^{\pi,N}(\omega^n), \widehat{W}(\psi^m)\} - cx^{\pi,N}(\omega^n). \quad (3.8) \)

The estimate \( \overline{F}^\pi \) represents an average over \( N \) samples of the sequence \( W^1(\omega), \dots, W^n(\omega) \), and \( M \) samples of the testing variable \( \widehat{W}(\psi) \).

# 3.3 Uncertainty modeling

Let \( f^W(w) \) be the distribution of \( W \) (this might be discrete or continuous), with cumulative distribution function \( F^W(w) = \text{Prob}[W \le w] \).