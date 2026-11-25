With two terms (1+x), we get the diagonal crossing the y axis at (0,1). With three terms (1+x+pow(x,2)/fac(2)), we can see the beginning of a convergence:

![](bbox=[0.17, 0.14, 0.78, 0.45])

With ten terms we are doing rather well, especially for values larger than -3:

![](bbox=[0.17, 0.515, 0.78, 0.83])

If we don't think too much about it, we might believe that we could get better and better approximations simply by using more and more terms. However, there are