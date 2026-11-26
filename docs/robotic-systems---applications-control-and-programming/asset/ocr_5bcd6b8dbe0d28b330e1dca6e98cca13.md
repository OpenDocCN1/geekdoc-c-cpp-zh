selected parts out of peaks. These randomly selected parts were used to network can learn to recognize what is or what is not a search pattern (peak). All patterns were normalized to the square of a bitmap of the edge of size a = 10. The effort is always to choose the size of training set as small as possible, because especially backpropagation networks increases their computational complexity with the size of a training set.

![](bbox=[0.12, 0.21, 0.88, 0.28])

Fig. 10. Graphic representation of learning patterns (S vectors) that have been made by selection from training data set. The first three patterns represent peaks. Next four patterns are representatives of non-peak “not-interested” segments of values

| No. | S | T |
|---|---|---|
| 0. | -----+ | -----++ | -----+++ | -----++++ | -----+++++
-----++++ | -----++++ | -----+++++ | -----++++ | -----+++++ | -+ |
| 1. | -----+ | -----+ | -----+ | -----++ | -----++
-----++++ | -----++++ | -----++++ | -----++++ | -----++++ | -+ |
| 2. | -----+ | -----+ | -----+ | -----++ | -----++
-----++++ | -----++++ | -----++++ | -----++++ | -----++++ | -+ |
| 3. | -----+ | -----+ | -----+ | -----+ | -----+
-----+ | -----+ | -----+ | -----+ | -----++++ | +- |
| 4. | -----+ | -----+ | -----+ | -----+ | -----+
-----+ | -----+ | -----+ | -----+ | -----++++ | +- |
| 5. | -----+ | -----+ | -----++ | -----++ | -----++
-----++++ | -----++++ | -----++++ | -----++++ | -----++++ | -+ |
| 6. | -----+ | -----+ | -----+ | -----+ | -----+
-----+ | -----++ | -----+++ | -----++++ | -----+++++ | -+ |

Table 1. Vectors T and S from the learning pattern set. Values of ‘-1’ are written using the character ‘-’ and values of ‘+1’ are written using the character ‘+’ because of better clarity