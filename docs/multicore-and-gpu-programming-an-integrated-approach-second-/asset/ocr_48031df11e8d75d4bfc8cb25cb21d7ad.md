# Explicit memory Management

# Unified Memory

| | Explicit memory Management | | Unified Memory |
|---|---|---|---|
| 1 | int main (int argc, char **argv) | 1 | device _managed _ int hist [BINS]; |
| 2 | { | 2 | int main (int argc, char **argv) |
| 3 | PQMImage inImg (argv[1]); | 3 | { |
| 4 | | 4 | PQMImage inImg (argv[1]); |
| 5 | int *d_in, *h_in; | 5 | int *in; |
| 6 | int *d_hist, *h_hist, *cpu_hist; | 6 | int *cpu_hist; |
| 7 | int i, N, bins; | 7 | int i, N, bins; |
| 8 | | 8 | |
| 9 | h_in = (int *) inImg.pixels; | 9 | N = ceil ((inImg.x_dim * inImg.y_dim) / 4.0); |
| 10 | N = ceil ((inImg.x_dim * inImg.y_dim) / 4.0); | 10 | |
| 11 | | 11 | bins = inImg.num_colors + 1; |
| 12 | bins = (inImg.num_colors + 1); | 12 | |
| 13 | h_hist = (int *) malloc (bins * sizeof (int)); | 13 | cpu_hist = (int *) malloc (bins * sizeof (int)); |
| 14 | cpu_hist = (int *) malloc (bins * sizeof (int)); | 14 | |
| 15 | | 15 | CPU_histogram (inImg.pixels, inImg.x_dim * |
| 16 | CPU_histogram (inImg.pixels, inImg.x_dim * | 16 | inImg.y_dim, cpu_hist, bins); |
| 17 | inImg.y_dim, cpu_hist, bins); | 17 | |
| 18 | | 18 | cudaMallocManaged ((void **) &in, sizeof (int) * N); |
| 19 | cudaMalloc ((void **) &d_in, sizeof (int) * N); | 19 | |
| 20 | cudaMalloc ((void **) &d_hist, sizeof (int) * bins); | 20 | memcpy (in, inImg.pixels, sizeof (int) * N); |
| 21 | cudaMemcpy (d_in, h_in, sizeof (int) * N, | 21 | cudaMalloc (hist, 0, bins * sizeof (int)); |
| 22 | cudaMemcpyHostToDevice); | 22 | cudaMemset (hist, 0, bins * sizeof (int)); |
| 23 | cudaMalloc (d_hist, 0, bins * sizeof (int)); | 23 | |
| 24 | | 24 | GPU_histogram_atomic <<< 16, 256 >>> (in, N, hist); |
| 25 | GPU_histogram_atomic <<< 16, 256 >>> (d_in, N, d_hist); | 25 | |
| 26 | | 26 | cudaDeviceSynchronize (); // Wait for the GPU to finish |
| 27 | cudaMemcpy (h_hist, d_hist, sizeof (int) * bins, | 27 | |
| 28 | cudaMemcpyDeviceToHost); | 28 | cudaFree ((void *) in); |
| 29 | | 29 | |
| 30 | cudaFree ((void *) d_in); | 30 | free (cpu_hist); |
| 31 | cudaFree ((void *) d_hist); | 31 | |
| 32 | free (h_hist); | | |
| 33 | free (cpu_hist); | | |

FIGURE 6.20 Explicit memory management (bottom/left) and managed memory-based (top/right) main functions for calculating the histogram of an image.