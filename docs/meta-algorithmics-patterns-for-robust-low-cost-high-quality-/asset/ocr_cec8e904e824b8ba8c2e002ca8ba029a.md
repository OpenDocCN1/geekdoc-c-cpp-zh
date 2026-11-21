# Table 7.2 Accuracy of each recognizer for different object rule subranges. The classification accuracy is either for “outdoors” versus “indoors,” “rural” versus “urban,” or “home” versus “business,” and errors are classifications as “indoors,” “urban” or “business”

| Object Rule | Recognizer A | Recognizer B | Recognizer C |
|---|---|---|---|
| \multicolumn{4}{c}{Indoors vs. outdoors} |
| 1. Trees + Buildings > 5 (pct = 0.204) | 0.993 | 0.974 | 0.981 |
| 2. Trees + Buildings = 5 (pct = 0.266) | 0.988 | 0.967 | 0.976 |
| 3. Trees + Buildings = 4 (pct = 0.319) | 0.967 | 0.943 | 0.946 |
| 4. Trees + Buildings <= 9 (pct = 0.211) | 0.898 | 0.901 | 0.904 |
| \multicolumn{4}{c}{Rural vs. urban} |
| 1. Trees – Buildings > 3 (pct = 0.093) | 0.945 | 0.937 | 0.938 |
| 2. Trees – Buildings = 3 (pct = 0.123) | 0.933 | 0.929 | 0.928 |
| 3. Trees – Buildings = 2 (pct = 0.144) | 0.887 | 0.876 | 0.873 |
| 4. Trees – Buildings <= 1 (pct = 0.640) | 0.767 | 0.788 | 0.834 |
| \multicolumn{4}{c}{Home vs. business} |
| 1. Chairs – Desks > 2 (pct = 0.042) | 0.904 | 0.913 | 0.921 |
| 2. Chairs – Desks = 2 (pct = 0.227) | 0.809 | 0.834 | 0.844 |
| 3. Chairs – Desks = 1 (pct = 0.585) | 0.756 | 0.767 | 0.804 |
| 4. Chairs – Desks < 1 (pct = 0.146) | 0.766 | 0.819 | 0.754 |

In Table 7.3, the accuracy of each of the three recognizers is provided for each of the three classes. The reader can compute the values in Table 7.3 by summing the “pct” values multiplied by the accuracy values in Table 7.2. The overall accuracy of Recognizers A, B, and C are 0.769, 0.771, and 0.796, respectively.

The Predictive Select pattern uses the subclass accuracies to select one of the recognizers. For example, suppose that for a new image to be analyzed, Categorizer A finds 4 trees and 1 building; Categorizer B finds 4 trees and 2 buildings; and Categorizer C finds 3 trees and 2 building

# Table 7.3 Accuracy of each recognizer for different object rule ranges. The overall accuracy is the mean of the accuracies for the complete “outdoors” (indoors vs. outdoors, followed by rural vs. urban) and the complete “indoors” (indoors vs. outdoors, followed by home vs. business)

| Object Rule | Recognizer A | Recognizer B | Recognizer C |
|---|---|---|---|
| 1. Indoors vs. outdoors | 0.963 | 0.947 | 0.952 |
| 2. Rural vs. urban | 0.821 | 0.832 | 0.861 |
| 3. Home vs. business | 0.776 | 0.796 | 0.811 |
| 4. (1) x (2) = outdoors accuracy | 0.791 | 0.788 | 0.820 |
| 5. (1) x (3) = indoors accuracy | 0.747 | 0.754 | 0.772 |
| 6. (4) + (5)/2 = overall accuracy | 0.769 | 0.771 | 0.796 |