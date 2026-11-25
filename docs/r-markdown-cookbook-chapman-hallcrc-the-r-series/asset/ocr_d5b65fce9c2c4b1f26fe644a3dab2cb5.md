There are multiple ways of including images in a LaTeX environment. Here is only one of them (it does not precisely reproduce the box style defined in the CSS above):

```
\newenvironment{infobox}[1]
{
\begin{itemize}
\renewcommand{\labelitemi}{}
\raisebox{- .7height}[0pt][0pt]{
\setkeys{Gin}{width=3em,keepspaceratio}
\includegraphics{images/#1}}
}
\setlength{\fboxsep}{1em}
\begin{blackbox}
\item
}
\end{blackbox}
\end{itemize}
}
```

Below we show more example blocks with different icons:

![](bbox=[0.05, 0.5, 0.2, 0.63])

> **NOTICE!**
> 
> Thank you for noticing this **new notice**! Your noticing it has been noted, and *will be reported to the authorities*!

![](bbox=[0.05, 0.79, 0.2, 0.93])