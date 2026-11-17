the size of which is \( N \times (2h + 1) \) as there are \( 2h \) coefficients \( A_i \) and \( B_i \), \( 1 \le i \le h \). The multiplication \( T^T T \) leads to the following \( (2h + 1) \times (2h + 1) \) covariance matrix:

```
[ \begin{matrix} N & \sum_{t=1}^N \sin(w_1 x_t) & \sum_{t=1}^N \cos(w_1 x_t) & \cdots & \sum_{t=1}^N \cos(w_h x_t) \\ \sum_{t=1}^N \sin(w_1 x_t) & \sum_{t=1}^N \sin^2(w_1 x_t) & \sum_{t=1}^N \sin(w_1 x_t) \cos(w_1 x_t) & \cdots & \sum_{t=1}^N \sin(w_1 x_t) \cos(w_h x_t) \\ \sum_{t=1}^N \cos(w_1 x_t) & \sum_{t=1}^N \cos(w_1 x_t) \sin(w_1 x_t) & \sum_{t=1}^N \cos^2(w_1 x_t) & \cdots & \sum_{t=1}^N \cos(w_1 x_t) \cos(w_h x_t) \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ \sum_{t=1}^N \sin(w_h x_t) & \sum_{t=1}^N \sin(w_h x_t) \sin(w_1 x_t) & \sum_{t=1}^N \sin(w_h x_t) \cos(w_1 x_t) & \cdots & \sum_{t=1}^N \sin(w_h x_t) \cos(w_h x_t) \\ \sum_{t=1}^N \cos(w_h x_t) & \sum_{t=1}^N \cos(w_h x_t) \sin(w_1 x_t) & \sum_{t=1}^N \cos(w_h x_t) \cos(w_1 x_t) & \cdots & \sum_{t=1}^N \cos^2(w_h x_t) \end{matrix} ]
```

where the summations are over all N points. The vector \( T^T Y \) of size \( (2h + 1) \times 1 \) is:

```
T^T Y = [ \begin{matrix} \sum_{t=1}^N y_t \\ \sum_{t=1}^N y_t \sin(w_1 x_t) \\ \sum_{t=1}^N y_t \cos(w_1 x_t) \\ \vdots \\ \sum_{t=1}^N y_t \sin(w_h x_t) \\ \sum_{t=1}^N y_t \cos(w_h x_t) \end{matrix} ]
```

where the outcome vector Y contains N values \( y_t \), \( 1 \le t \le N \).