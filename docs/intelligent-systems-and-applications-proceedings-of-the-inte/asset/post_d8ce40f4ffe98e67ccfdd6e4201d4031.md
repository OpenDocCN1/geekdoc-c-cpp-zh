
is transformed using 1D-DCT on each column, then padding zeros beyond high-frequency. After 1D-IDCT on new-sized column, it is sub-sampled into two sub frames and independently coded, as in Fig. 1 (a). After zero padding, pixels are more correlated and can lead to higher quality when one description is lost. When only one description is received, as in Fig. 1 (b), the other description is estimated using correctly received description and then merged together to conceal error and fix missing information.

But this technique pads the same number of zeros for every frame without considering the frame complexity. When most objects in a frame are smooth or a frame is simple, excessively padding zeros cannot improve spatial correlation resulting in additional computation. The efficacy of zero padding can be further improved when we preprocess each frame to decide how many zeros should be padded.

![](img/207b1156b3e1975e9436d1783250becc_1218_0.png)

## 3 Multiple Description Coding with Zero Padding based on Quincunx Pixel Distribution

In this section, we introduce a basic MDC method, named Multiple Description Coding with Zero Padding based on spatial Quincunx distribution (QZP-MDC), for analyzing the trade-off between rate and distortion. First, each frame in the sequence is extended by padding zeros beyond high-frequency components as Fig. 2. We use DCT to transform frames between spatial domain and frequency domain. In the frequency domain, two padding directions, horizontal and vertical, are taken into considerations.

![](img/207b1156b3e1975e9436d1783250becc_1219_0.png)

Fig. 2. The data flow for a multiple description coding with quincunx pixels distribution based on zero padding.

Then the pixels in those frames are distributed in quincunx mapping as two descriptions. Quincunx mapping is like a check board, as shown in Fig. 3, with the white blocks, named Quincunx Signal A (QSA), and the non-white blocks, named Quincunx Signal B (QSB). Each pixel in QSA and QSB, except the pixels locating at edges and corners, is surrounded by the pixels in the other pixels group. Therefore, we can efficiently utilize the means of nearby pixels to conceal the missing pixels.

![](img/207b1156b3e1975e9436d1783250becc_1219_1.png)

Fig. 3. A quincunx pixels distributed frame.

While transmitting descriptions on error-prone network, some packets may be dropped due to unreliable channels. To avoid quality deterioration, the missing description is concealed by nearby pixels from the other description. As shown in Fig. 3, the missing pixel X in the missing description QSA is replaced by the means of a, b, c, and d.

## 4 Distortion Estimation in Zero Padding

Before we discuss the rate and distortion, we want to obtain the actual distortion of each frame with different numbers of padded zeros, and every frame must be actually calculated. It spends too much time, so we deduce a model which can help us to rapidly estimate the distortion, called Standard Deviation for Distortion Estimation (STD-DE). Based on QZP-MDC, we focus on one of two received descriptions. Firstly, the distortion d can be represented as (d1 + d2)/2 where d1 and d2 denote the distortions of two received descriptions. By the definition of Mean Squared Error (MSE), d1 and d2 can be calculated by,

d_1 = \frac{1}{MN} \sum_{0 \le x < M} \sum_{0 \le y < N} (X(x, y) - X_1(x, y))^2 ,

d_2 = \frac{1}{MN} \sum_{0 \le x < M} \sum_{0 \le y < N} (X(x, y) - X_2(x, y))^2 ,

where X_1 and X_2 are the reconstructions of two received descriptions and original size of the frame is width M and height N. Next, we can express d as

d = \frac{1}{4MN} \sum_{0 \le x < M} \sum_{0 \le y < N} ((2X(x, y) - X_+(x, y))^2 + X_-(x, y)^2) ,

where X_+ is the sum of X_1 + X_2 and X_- is the difference of X_1 - X_2. Then, X_+ can be shown in

X_+ = \sum_{0 \le u \le M_p} \sum_{0 \le v \le N_p} (F_p(u, v) + F_b(u, v)) a_{dct}(u, v) \alpha(u, x) \beta(v, y)

where F_p and F_b are the frequencies of two received descriptions. a_{dct} is parameter of inverse DCT, \alpha(x, u) = \cos \frac{(2x+1)u\pi}{2M} , \beta(v, y) = \cos \frac{(2y+1)v\pi}{2N} . F_a and F_b can be deduced by Y_a and Y_b which are reconstructed with zero padding. Therefore,

\sum_{0 \le u \le M_p} \sum_{0 \le v \le N_p} (Y_a(x, y) + Y_b(x, y)) a_{dct_p}(x, y) \alpha_p(u, x) \beta_p(v, y)

where M_p is the width of a frame after padding zeros, N_p is the height of frame after padding zeros, a_{dct_p} is the parameter of DCT, \alpha_p(u, x) = \cos \frac{(2x+1)u\pi}{2M_p} , \beta_p(v, y) = \cos \frac{(2y+1)v\pi}{2N_p} . We next utilize nearby pixels to conceal errors. Therefore,

Y_a = \begin{cases} \frac{1}{4} Y(x, y) , & (x, y) \in QSA \\ \frac{1}{4} (Y(x-1, y) + Y(x+1, y) + Y(x, y-1) + Y(x, y+1)) , & (x, y) \in QSB \end{cases}

Y_b = \begin{cases} \frac{1}{4} (Y(x-1, y) + Y(x+1, y) + Y(x, y-1) + Y(x, y+1)) , & (x, y) \in QSA \\ Y(x, y) , & (x, y) \in QSB \end{cases}

where Y is the original frame with zero padding. Although there are some error allocating at edge and corner of a frame, ignoring these errors can be generally allocated. Furthermore, F_a(u, v) + F_b(u, v) can be deduced as

F_a(u, v) + F_b(u, v) = \sum_{0 \le x \le M_p} \sum_{0 \le y \le N_p} (Y(x, y) + \frac{1}{4} (Y(x-1, y) + Y(x+1, y) + Y(x, y-1) + Y(x, y+1))) a_{dct}(x, y) \alpha(u, x) \beta(v, y)

where Y(x, y-1) + Y(x, y+1) is represented as Y_+. Furthermore, Y(x, y) = \sum_{0 \le u \le M_p} \sum_{0 \le v \le N_p} F_p(u, v) a_{dct_p}(u, v) \alpha_p(u, x) \beta_p(v, y) , and Y_+ = \sum_{0 \le u \le M_p} \sum_{0 \le v \le N_p} F_p(u, v) a_{dct_p}(u, v) \alpha_p(u, x) \beta_p(v, y) (1 + \frac{1}{2} (\cos \frac{(2u+1)\pi}{2M_p} + \cos \frac{(2v+1)\pi}{2N_p})) . Let C_+ = 1 + \frac{1}{2} (\cos \frac{(2u+1)\pi}{2M_p} + \cos \frac{(2v+1)\pi}{2N_p}) , F_a(u, v) + F_b(u, v) = F_p(u, v) C_+(u, v) , so X_+ can be represented as,

X_+ = \sum_{0 \le u \le M} \sum_{0 \le v \le N} (F_p(u, v) C_+(u, v)) a_{dct}(u, v) \alpha(u, x) \beta(v, y)

On the other hand,

X_- = \sum_{0 \le u \le M} \sum_{0 \le v \le N} (F_a(u, v) - F_b(u, v)) a_{dct}(u, v) \alpha(u, x) \beta(v, y)

Based on above functions, F_a(u, v) - F_b(u, v) can be shown as

F_a(u, v) - F_b(u, v) = \sum_{0 \le x \le M_p} \sum_{0 \le y \le N_p} (p(x, y)(Y(x, y) - \frac{1}{4}(Y(x-1, y) + Y(x+1, y) + Y(x, y-1) + Y(x, y+1)))) a_{dct}(x, y) \alpha(u, x) \beta(v, y)

Let C_- = 1 - \frac{1}{2} (\cos \frac{(2u+1)\pi}{2N_p} + \cos \frac{(2v+1)\pi}{2N_p}), we can rewrite X_- as

X_- = \sum_{0 \le u \le M} \sum_{0 \le v \le N} \left( \left| \sum_{0 \le x \le M_p} \sum_{0 \le y \le N_p} \left( \frac{Y(x, y) \sum_{0 \le x \le M_p} \sum_{0 \le y \le N_p} a_{dct}(u, v) C_-(u, v)}{a_{dct}(u, v) \alpha(u) \beta(v)} \right) \right| \right)

where y(x, y) be defined as R(x, y) = \begin{cases} 1 & (x, y) \in QSA \\ -1 & (x, y) \notin QSA \end{cases}.

Now, we have new functions to express X_+ and X_-. Furthermore, we can rewrite the distortions as d = EST_+ + EST_- , where EST_+ = \frac{1}{4MN} \sum_{0 \le x \le M} \sum_{0 \le y \le N} (2X(x, y) - X_+(x, y))^2 and EST_- = \frac{1}{4MN} \sum_{0 \le x \le M} \sum_{0 \le y \le N} X_-(x, y)^2.

## 5 Finding the Acceptable Trade-off between Rate and Distortion

If the number of padded zeros increase, not only average distortion of side information is reduced but also the redundancy increased. For searching the best number of padded zeros, we define Rate-Distortion Trade-off Indicator (RDTI) which contains standardized Normalized Zero Padded (NZP) and Normalized Average Distortion of Side Information (NAD), where NZP represents the sizes of data transferred divided by the original data sizes and NAD represents that average distortion of side information divided by original average distortion of side information. The RDTI can be defined as follows.

RDTI = NZP \times \alpha + NAD \times (1 - \alpha)

where \alpha represents the weight. In this paper we assume that NZP and NAD are equivalent importance, therefore assigned to 0.5. By the definitions of NZP and NAD, if RDTI is more than 1, means that the number of padded zeros and Average Distortion of Side Information perform inefficiently. On the contrary, if RDTI is less than 1, means that the number of padded zeros and average distortion of side information perform efficiently.
