Eine Hilfsmethode erzeugt eine Matrix und füllt sie mit Zufallszahlen zwischen 0 und 9:

```
private double[,] createMatrix(int rows, int cols)
{
    double[,] mtrx = new double[rows, cols];

    Random r = new Random();
    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < cols; j++)
        {
            mtrx[i, j] = r.Next(10); // 0 ... 9
        }
    }
    return mtrx;
}
```

# Variante 1 (normale sequenzielle Multiplikation):

```
private double[,] MultSequential(double[,] A, double[,] B)
{
    int A_Rows = A.GetLength(0); // Zeilenzahl erste Matrix
    int A_Cols = A.GetLength(1); // Spaltenzahl " "
}
```

Die Zeilenanzahl der zweiten Matrix muss der Spaltenzahl der ersten Matrix entsprechen, auf eine Variable B_Rows kann also verzichtet werden.

```
int B_Cols = B.GetLength(1);
```

# Ein leeres Ergebnisarray deklarieren:

```
double[,] C = new double[A_Rows, B_Cols];
```

# Drei ineinander verschachtelte Schleifen:

```
for (int i = 0; i < A_Rows; i++) // für alle Zeilen von A
{
    for (int j = 0; j < B_Cols; j++) // ... alle Spalten von B
    {
        for (int k = 0; k < A_Cols; k++) // ... alle Spalten von A
        {
            C[i, j] += A[i, k] * B[k, j];
        }
    }
}
```

Ein Element der Ergebnismatrix wird aus der Zeilensumme der einzelnen Multiplikationen berechnet:

```
C[i, j] += A[i, k] * B[k, j];
    }
}
return C;
}
```