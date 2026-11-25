4Frankly speaking, I rarely use tables by myself, so I'm not highly motivated to learn how to create sophisticated tables.

5If you need the support for other output formats such as LaTeX and Word, the gtsummary package (Sjoberg et al., 2020) has made some extensions based on gt that look very promising: https://github.com/ddsjoberg/gtsummary.

+   • reactable (Lin, 2020): Similar to DT, this package also creates interactive tables based on a JavaScript library. Frankly speaking, it looks better than DT in several aspects in my eyes (such as row grouping and aggregation, and embedding HTML widgets). Had reactable existed in2015,Iwould not have developed DT. That said, reactable does not contain allthe features of DT,soyoumayreadits documentationandseewhich one fits yourpurpose better: https://glin.github.io/reactable/.

+   • rhandsontable (Owen, 2018): Also similar to DT, and has an Excel feel (e.g., you can edit data directly in the table). Visit https://jrowen.github.io/rhandsontable/ to learn more about it.

+   • pixiedust (Nutter, 2020): Features creating tables for models (such as linear models) converted through the broom package (Robinson et al., 2020). It supports Markdown, HTML, and LaTeX output formats. Its repository is at https://github.com/nutterb-/pixiedust.

+   • stargazer (Hlavac, 2018): Features formatting regression models and summary statistics tables. The package is available on CRAN at https://cran.r-project.org/package=stargazer.

+   • xtable (Dahl et al., 2019): Perhaps the oldest package for creating tables—the first release was made in 2000. It supports both LaTeX and HTML formats. The packageisavailableonCRAN athttps://cran.r-project.org/ package=xtable.

I'm not going to introduce the rest of packages, but will just list them here: tables (Murdoch, 2020), pander (Daróczi and Tsegelskyi, 2018), tangram (Garrett, 2020), ztable (Moon, 2018), and condformat (Oller Moreno, 2020).