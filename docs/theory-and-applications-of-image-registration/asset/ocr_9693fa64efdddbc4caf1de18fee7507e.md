# 6.3.1 Finding the Rotation Parameter

The angle of rotation of the test image with respect to the reference image will be a value between $0$ and $2\pi$; therefore, a 1-D array with 360 entries is created to record angles of lines in the test image with respect to lines in the reference image. The entries of the array are initially set to 0. A directed line is randomly selected from each image, and the angle $\theta$ of the line in the test image with respect to the line in the reference image is determined, and the entry $\theta$ of the array is incremented by 1. When randomly selected lines correspond, they produce the same angle, and when randomly selected lines do not correspond, they produce angles that randomly fall between 0 and $2\pi$. If the process is repeated sufficiently, a peak will appear in the histogram at the angle representing the rotational difference between the images.

The following algorithm describes the steps needed to find the rotation of the test image with respect to the reference image. Parameter $h_1$ is the minimum height of a peak needed for its location to be taken as the rotational difference between the images, and parameter $h_2$ is the minimum difference needed between a peak and the entries at its left and right sides in the histogram to consider the peak robust enough to be useful.

# Algorithm 6.1a Finding the rotation parameter using lines

Given directed lines $\{l'; i = 1, \dots, m\}$ in the reference image and directed lines $\{l'; j = 1, \dots, n\}$ in the test image, this algorithm finds rotation $\hat{\theta}$ of the test image with respect to the reference image. In the following, $V_r = [a' \ b' \ c']

+   1. Allocate a 1-D array with 360 entries and initialize all entries to 0. Also, let $h_r = 0$ and $t = 0$.
+   2. Select a random line $l'$ from the reference image and a random line $l'$ from the test image, and increment $t$ by 1.
+   3. Find angle $\theta$ of $l'$ with respect to $l'$. Then, increment entry $\theta$ of the histogram by 1. If the value at entry $\theta$ in the histogram is $h$, then if $h \ge h_1$ and $h$ is greater than entries to its left and right sides by $h_2$, go to Step 4. Otherwise, if $t \ge t_m$ let $\hat{\theta} = \hat{\theta}$ and go to Step 4. If $t < t_m$ and $h > h_r$, let $h_r = h$, $\hat{\theta} = \theta$, and go to Step 2.
+   4. Return $\hat{\theta}$ as the rotation of the test image with respect to the reference image.