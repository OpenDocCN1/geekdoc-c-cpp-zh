```
knitr::kable(mtcars[1:2, 1:2], "html")
```

```
<table>
<thead>
<tr>
<th style="text-align:left;"> </th>
<th style="text-align:right;"> mpg </th>
<th style="text-align:right;"> cyl </th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align:left;"> Mazda RX4 </td>
<td style="text-align:right;"> 21 </td>
<td style="text-align:right;"> 6 </td>
</tr>
<tr>
<td style="text-align:left;"> Mazda RX4 Wag </td>
<td style="text-align:right;"> 21 </td>
<td style="text-align:right;"> 6 </td>
</tr>
</tbody>
</table>
```

```
knitr::kable(head(mtcars[, 1:4]), "latex")
```

```
\begin{tabular}{l|r|r|r}
\hline
& mpg & cyl & disp & hp \\
\hline
Mazda RX4 & 21.0 & 6 & 160 & 110 \\
\hline
Mazda RX4 Wag & 21.0 & 6 & 160 & 110 \\
\hline
Datsun 710 & 22.8 & 4 & 108 & 93 \\
\hline
Hornet 4 Drive & 21.4 & 6 & 258 & 110 \\
\hline
Hornet Sportabout & 18.7 & 8 & 360 & 175 \\
\hline
Valiant & 18.1 & 6 & 225 & 105 \\
\hline
\end{tabular}
```