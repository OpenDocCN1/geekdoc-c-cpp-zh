
```cpp
b = new float[X * Y];
...
// main body : RGB -> LAB conversion
for (j = 0; j < Y; j++)
for (i = 0; i < X; i++)
{
loc = j * X + i;
RGB2LAB (R[loc], G[loc], B[loc], L[loc], a[loc], b[loc]);
}

// convolution
for (j = 0; j < Y; j++)
for (i = 0; i < X; i++)
{
double temp;
temp = 5.0 * pixel_L (i, j);
temp -= (pixel_L (i - 1, j) + pixel_L (i + 1, j) + pixel_L (i, j - 1) + pixel_L (i, j + 1));
loc = j * X + i;
new_L[loc] = round (temp);
if (new_L[loc] <= 0) new_L[loc] = 0;
}
}

// LAB -> RGB inverse color conversion
for (j = 0; j < Y; j++)
for (i = 0; i < X; i++)
{
loc = j * X + i;
LAB2RGB (new_L[loc], a[loc], b[loc], R[loc], G[loc], B[loc]);
// Fix conversion under-/overflow which is
// just a shortcut replacing proper normalization.
// max_value represents the maximum value of a
// color.
if (R[loc] < 0)
R[loc] = 0;
else if (R[loc] > max_value)
R[loc] = max_value;
if (G[loc] < 0)
G[loc] = 0;
else if (G[loc] > max_value)
G[loc] = max_value;
if (B[loc] < 0)
B[loc] = 0;
else if (B[loc] > max_value)
B[loc] = max_value;
}
...
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_908_0.png)

## FIGURE 11.3
An illustration of the application of a 3 x 3 convolution kernel for sharpening an image. The calculation for one of the pixels of the “sharpened” luminance plane is shown in detail. A normalization of the new L’ plane is required, as the convolution can result in luminance values that are outside the nominal range [0, 2^n - 1], where n are the bits per color component.

The time complexity of the code fragment in Listing 11.1 is clearly a linear function of the number of pixels involved, i.e., $\in \Theta(X \cdot Y)$. A simple timing test also exposes this relationship: measuring execution time of the above program for different-size (pixel-wise) input images produces the scatter plot of Fig. 11.4. Fig. 11.4 leaves little doubt on the linear relationship between pixel count and execution time. If we were to express the relationship between execution time and picture size in terms of bytes (i.e., how many bytes it takes to represent the input image), then we could modify the regression equation of Fig. 11.4 as follows:

$$t_{comp} = \frac{1.98 \cdot 10^{-07} sec/pixel}{3 B/pixel} \cdot L + 0.00028 sec \approx 6.6 \cdot 10^{-08} sec/B \cdot L, \quad (11.2)$$

where $L = 3X \cdot Y$ is the size of the input, with each pixel being represented by 3 bytes, one per color component.

We should expect to get this linear behavior (bar any discrepancies caused by CPU caches) for sequential execution on any contemporary CPU, although the slope of the line would be different based on how fast the CPU is. In general we should expect to get

$$t_{comp} = p \cdot L, \quad (11.3)$$

![](img/3bb2d26f75394d1c5a3c31f11b290faf_909_0.png)

## FIGURE 11.4
Execution time of the sharpen convolution in Listing 11.1 on an AMD Ryzen 3900X CPU, versus the input image size. Times are averaged over 100 runs. The regression line coefficients are also shown.

| Symbol | Description | Unit |
| :--- | :--- | :--- |
| \( a \) | Constant \(\ge 1\) used in the data distribution cost model. It is greater than 1 when used to account for the extra data that need to be communicated to a node in order to eliminate data interdependencies | N/A |
| \( b \) | The constant overhead associated with load distribution | \( Byte \) |
| \( b_i \) | A node-specific constant overhead associated with load distribution | \( Byte \) |
| \( c \) | Constant \(\ge 1\) used in the result collection cost model that is analogous to \( a \) | N/A |
| \( d \) | The constant overhead associated with result collection | \( Byte \) |
| \( e_i \) | A load-independent computational overhead at node \( P_i \) | \( Byte \) |
| \( L \) | The load that has to be processed/volume of input data | \( Byte \) |
| \( l \) | Inversely proportional to the speed of the communication links in a homogeneous network | \( sec/B \) |
| \( l_i \) | Inversely proportional to the speed of the link connecting \( P_i \) and its load-originating node | \( sec/B \) |
| \( p \) | Inversely proportional to the processing speed of a processor in a homogeneous platform | \( sec/B \) |
| \( p_i \) | Inversely proportional to the speed of \( P_i \) | \( sec/B \) |
| \( par_i \) | Part of the load \( L \) assigned to \( P_i \), hence \( 0 \le par_i \le 1 \); \( P_i \)’s total load assignment is \( par_i L + e_i \) | N/A |

where \( p \) is a node-specific constant that could be regarded as being inversely proportional to the speed of a node. Table 11.1 summarizes the symbols used in this chapter and their semantics.

Thus, if we were to assign \(0 \le part_i \le 1\) of an image to a node \(P_i\), we would expect the computation to last for

\(t_{comp}^{(i)} = p_i \cdot part_i \cdot L.\) (11.4)

One could argue that the model of Eq. (11.4) is lacking: what about the cost of allocating all those big arrays that hold the color components? We can augment our model to accommodate any residual costs \(e_i\), which are independent of the input:

\(t_{comp}^{(i)} = p_i(part_i \cdot L + e_i).\) (11.5)

The overhead \(e_i\) is assumed to be node-specific for extra flexibility.

Sending \(part_i \cdot L\) volume of data to a remote node and then collecting the outcome of the computation could entail some significant communication cost. Communication cost is generally not application-specific in the sense that what matters is the communicated volume and not the semantics of what is communicated. Thus, a communication cost model needs to be derived only once for a particular installation, as long as the hardware and software communication stack (including any OS and user-space libraries) remain unchanged.

Communication cost can be measured with the assistance of a “ping-pong” program that measures the time elapsed between sending a message, having it bounce at its destination, and receiving it back at its origin. By varying the message size, one can estimate the transmission rate \(l^4\) as the regression line intercept\(^5\):

\(t_{comm} = l \cdot V.\) (11.6)

where \(V\) is the volume of data communicated.

Eq. (11.6) requires a number of refinements before it is suitable for describing the communication costs in our example. Firstly, it falls short of describing the distribution cost. As shown in Fig. 11.5, because the calculation of each new luminance value of a pixel requires four more surrounding pixels, processing \(part_i L\) input requires the presence in node \(P_i\) of extra data. Depending on the application, these extra data could be a percent \(\alpha - 1\) of the actual data to be processed, or a fixed overhead. In the first case we only need to multiply \(part_i L\) by \(\alpha\) to find the distributed communication demands:

![](img/3bb2d26f75394d1c5a3c31f11b290faf_911_0.png)

## FIGURE 11.5
Two examples of pixel regions that could be assigned to a remote node for processing. Case (a) involves a boundary row of pixels while (b) shows a more generic case. The highlighted regions surrounding the assigned pixels are also required for a convolution with a 3 x 3 kernel.

\( t_{comm} = l \cdot a \cdot part_i L \). In the latter case, we could incorporate the extra cost into an additional constant \( b \): \( t_{comm} = l(part_i L + b) \).

Our image sharpening example does not seem to fit either of the two cases, as the extra data are neither constant (in Fig. 11.5(a) only an extra row is required, while in Fig. 11.5(b) two are needed) nor proportional to the \( part_i L \).

A simple solution can be given to this problem if we assume that all the nodes will require two extra rows of pixels, thus having \( b = 2 \cdot 3 \cdot X \) (each row has \( X \) pixels, each with three color components). We can also be more specific if we assume that \( b_0 = b_{N-1} = 3 \cdot X \) and \( b_j = 2 \cdot 3 \cdot X \) for \( \forall j \neq 0, N-1 \), if \( P_0 \) gets the top and \( P_{N-1} \) the bottom rows.

The alternative (i.e., using a) is also possible if we expect to get more or less equal, row-wise partitioning of the data among our \( N \) compute nodes. Then, each would process approximately \( \frac{N}{rows} \) while requiring two extra rows of pixels. Based on this assumption we could have \( a = 1 + \frac{2}{N} = 1 + \frac{2}{N} \). In the next section we will be using \( b \) to refine our communication cost model for the image sharpening example.

In general, we will employ the following data distribution cost model\(^\text{6}\):

\(\ell_{dist}^{(i)} = l_i(a \cdot part_i \cdot L + b),\) (11.7)

where \( l_i \) is the inverse of the communication speed of the link connecting the master node and node \( P_i \).
