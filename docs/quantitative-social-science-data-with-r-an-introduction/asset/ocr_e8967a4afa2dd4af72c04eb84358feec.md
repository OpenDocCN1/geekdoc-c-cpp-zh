text to appear where pct_employment_deprived = 50 and where pct_depress = 15; using (x, y) coordinates, this means the text will appear at (50, 15).

```
library(tibble)
label <- tibble(
  label = "r = .808*",
  pct_employment_deprived = 50,
  pct_depress = 15
)
```

Now we can create our scatterplot showing the correlation between our two variables using the ggplot() function. We will set our x and y variables as global options by including the aes() argument in the ggplot() argument. By doing this, we do not need to specify the x and y variables in each function of the scatterplot code; that is, we do not need to include it for geom_point() etc.

Since we are using Pearson's correlation, which is based on linear relationships, we will include a linear best-fit line by using the geom_smooth() function and specifying in the argument method="lm", which means to use a linear model line, and that se=FALSE, which means not to plot the standard errors. By plotting the best-fit line we are getting a little ahead of ourselves (this is more appropriate for Chapter 11), but the line helps demonstrate the calculated correlation in the scatterplot.

Next, we will use the scale_y_continuous() and scale_x_continuous() functions to set the minimum and maximum values of the x- and y-axes. We do this by specifying the limits= in the arguments. First, we specify that limits=c(0, 45), which sets the y-axis from 0 to 45. Next, we specify that limits=c(0, 60), which sets the x-axis from 0 to 60.

The next line is the code for including the label we created (r = .808) on the scatterplot using the geom_text() function. In the argument, we specify that the label= is label and that the data= is the label tibble that we created above. To fine-tune the location of the text, we include the location of the text, which is the top right, by specifying vjust = "top" (vjust is for vertical justification) and hjust = "right" (hjust is for the horizontal justification. We set the size of the text by specifying size = 6; this number was chosen by simply trying a few different values.

Finally, we use the labs() function to include the titles for the scatterplot. Possibly more than anyone else in this book, this code chunk demonstrates that plots using ggplot2 really are a collection of different layers.1

```
library(ggplot2)
x11()
ggplot(data=simd2, mapping=aes(x=pct_employment_deprived, y=pct_depress)) +
  geom_point(position="jitter") +
  geom_smooth(method="lm", se=FALSE) +
```

1 Admittedly, this is a rather complicated coding exercise. Chapter 11 demonstrates a much simpler way to do this using the plot() and abline() functions.