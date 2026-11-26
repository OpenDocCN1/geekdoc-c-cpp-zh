Principal Component Analysis (PCA)[11] is used in this application to compare the acquired gesture with the gestures available in the database and recognize the intended gesture.

**Calculate number of images which are stored in Training Database**
we are considering 10 images in Training-database[12][21]

**Convert RGB images into Gray images**
RGB images take 3 values for each pixel (RED, GREEN, BLUE) but we want gray scale images.

**Calculate size of an image**
we are taking image of 100 X 100

**Reshaping of an image by converting this into 1-D column vector**
A column vector contains data for 1 complete image, so size of each column vector will be 1000 X 1. All images will be stored like this in T Matrix, T grows after each run. So the final size of T will be 10000 X 10.

**Calculate mean of all images**
Mi = (1/P)*sum (Ij), where P is number of images in Train Database, and Ij is the jth image. Mi is the mean of jth image.

**Compute the difference image for each image and merge all images**
Ai = Ti - Mi, where A represents new difference matrix of images. Size of A will be 10000 X 10

**Calculate surrogate of covariance matrix C=A'A'**
L = A'*A, A' is transpose of matrix A Size of L will be 10 X 10

**Calculate Eigenvalues and Eigenvectors**
[V D] = eig (L). Diagonal elements of D are Eigenvalues for both L=A'*A" And C=A*A'."