![](bbox=[0.12, 0.09, 0.48, 0.39])

![](bbox=[0.5, 0.09, 0.86, 0.39])

![](bbox=[0.12, 0.4, 0.48, 0.7])

![](bbox=[0.5, 0.4, 0.86, 0.7])

Figure 6.4  (a) This is the same as the Google Map image used in Fig. 6.2$a$, showing lines detected in an image at full resolution. (b) Lines detected in the same image at reduced resolutions. (c) Grouping of lines in (a) using information in (b). Lines persisting from the highest resolution to resolutions reduced by factors of 2, 4, 8, 16, and 32 are shown in red, green, blue, yellow, purple, and light blue, respectively. (d) Grouping of lines in the Microsoft Bing image of Fig. 6.2$b$ in the same manner.

The grouping of lines in Fig. 6.4$b$ in this manner is shown in Fig. 6.4$c$. Lines in groups 0, 1, 2, 3, 4, and 5 are shown in red, green, blue, yellow, purple, and light blue, respectively. Algorithm 6.1$c$ is used to determine whether a line persists from group $i$ to group $i+1$ for $i = 0$ to $4$. Parameters $\theta = 0$, $t_c = 0$, and $t_g = 0$ are assumed in Algorithm 6.1$c$ because the lines being compared are from the same image.

The grouping shown in Fig. 6.4$c$ is for the lines in Fig. 6.2$a$. The grouping obtained for the lines in Fig. 6.2$b$ are shown in Fig. 6.4$d$. When comparing the groupings obtained in Fig. 6.4$c$ and $d$, we see that many homologous lines