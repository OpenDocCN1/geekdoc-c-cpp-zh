```
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
MPI_Comm_size (MPI_COMM_WORLD, &N);
MPI_Status status;

int rowsPerProcess; // size of block per MPI process
int rowsAlloc = N;
if (M % N != 0) {
rowsAlloc = (M / N + 1) * N;
rowsPerProcess = rowsAlloc / N;
}

if (rank == 0) {
double *a = new double[N * rowsAlloc];
double *b = new double[N];
double *c = new double[N]; // result vector

for (int i = 0; i < N * M; ++i) A[i] = i; // initialize A & B
for (int i = 0; i < N; ++i) B[i] = 1;

MPI_Scatter (A, M * rowsPerProcess, MPI_DOUBLE, MPI_IN_PLACE, ←
0, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Bcast (B, N, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MV (A, B, C, M, rowsPerProcess); // root does its share of ←
the computation

// collect results now.
for (int i = 1; i < N - 1; ++i) {
MPI_Recv (C + rowsPerProcess * i, i * rowsPerProcess, MPI_DOUBLE ←
1, i, MPI_COMM_WORLD, &status);
}

// last process treated differently
MPI_Recv (C + rowsPerProcess * (N - 1), N - (N - 1) * ←
rowsPerProcess, MPI_DOUBLE, N - 1, RESTAG, MPI_COMM_WORLD, ←
&status);

for (int i = 0; i < N; ++i)
cout << C[i] << " ";
cout << endl;
}
else {
double *locA = new double[N * rowsPerProcess];
double *b = new double[N];
double *partC = new double[rowsPerProcess]; // partial result ←
vector

MPI_Scatter (NULL, M * rowsPerProcess, MPI_DOUBLE, locA, M * ←
rowsPerProcess, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Bcast (B, N, MPI_DOUBLE, 0, MPI_COMM_WORLD);

if (rank == N - 1)
```