```
// elimination:
for (Index i = j + 1; i < n; ++i) {
    const double pivot = A(j, j);
    if (pivot==0) error("can't solve: pivot=0");
    const double mult = A(i, j)/pivot;
    A[i].slice(j) = scale_and_add(A[j].slice(j), -mult, A[i].slice(j));
    b(i) -= mult * b(j);
}
}
```

We use swap_rows() and scale_and_multiply() to make the code more conventional and to save us from writing an explicit loop.

# 24.6.3 Testing

Obviously, we have to test our code. Fortunately, there is a simple way to do that:

```
void solve_random_system(Index n)
{
    Matrix A = random_matrix(n);    // see §24.7
    Vector b = random_vector(n);

    cout << "A = " << A << endl;
    cout << "b = " << b << endl;

    try {
        Vector x = classical_gaussian_elimination(A, b);
        cout << "classical elim solution is x = " << x << endl;
        Vector v = A * x;
        cout << "A * x = " << v << endl;
    }
    catch(const exception& e) {
        cerr << e.what() << std::endl;
    }
}
```

We can get to the catch clause in three ways:

+   * A bug in the code (but, being optimists, we don't think there are any)
+   * An input that trips up classical_elimination (we should have used elim_with_partial_pivot)
+   * Rounding errors