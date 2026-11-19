```
operator QString() const {
    return QString("%1/%2").arg(m_Numerator).arg(m_Denominator);
}

private:
    int m_Numerator, m_Denominator;
};
```

```
QTextStream& operator<<(QTextStream& os, const Fraction& f) {
    os << static_cast<QString>(f);
    return os;
}
```

```
int main() {
    Fraction frac(1,3);
    Fraction frac2(4);
    double d = frac;
    QString fs = frac;
    cout << "fs = " << fs << " d=" << d << endl;
    cout << frac << endl;
    cout << frac2 << endl;
    return 0;
}
```

+   1 Conversion constructor.
+   2 Conversion operator.
+   3 Explicit cast calls conversion operator.
+   4 Explicit constructor call.
+   5 Calls conversion operator.
+   6 Another conversion operator call.
+   7 Operator <<() called directly.

Here is the output of this program:

```
src/operators/fraction> ./fraction
fs= 1/3 d=0.333333
1/3
4/1
src/operators/fraction>
```