# # Contents

| [M-5] Manual entry | Function | Purpose |
| :--- | :--- | :--- |
| Complex | | |
| Re() | Re() | real part |
| | Im() | imaginary part |
| C() | C() | make complex |
| Shape & type | | |
| rows() | rows() | number of rows |
| | cols() | number of columns |
| | length() | number of elements of vector |
| eltype() | eltype() | element type of object |
| | orgtype() | organizational type of object |
| isreal() | isreal() | object is real matrix |
| | iscomplex() | object is complex matrix |
| | isstring() | object is string matrix |
| | ispointer() | object is pointer matrix |
| isrealvalues() | isrealvalues() | whether matrix contains only real values |
| isview() | isview() | whether matrix is view |
| Properties | | |
| issymmetric() | issymmetric() | whether matrix is symmetric (Hermitian) |
| | issymmetriconly() | whether matrix is mechanically symmetric |
| isdiagonal() | isdiagonal() | whether matrix is diagonal |
| diagcnt() | diagcnt() | count 0s on diagonal |
| Selection | | |
| select() | select() | select rows or columns |
| | st_select() | select rows or columns of view |