there is no more candidate in \((\cup Cut_j, \cup Sup_j, \cup Int_j)\), in which case it returns the masked table together with the solution set \((\cup Cut_j, \cup Sup_j, \cup Int_j)\).

The following example illustrates how to achieve a given anonymity requirement by performing a sequence of refinements, starting from the most masked table.

# Example 7.3

Consider the labelled table in Table 7.1, where Education and Gender have pre-specified taxonomy trees and the anonymity requirement:

+   {$(QID_1 = \{Education, Gender\}, 4), (QID_2 = \{Gender, Age\}, 11)$}.

Initially, all data records are masked to

+   \(\langle ANY\_Edu, ANY\_Gender, [1-99)\rangle\),

and

+   \(\cup Cut_t = \{ANY\_Edu, ANY\_Gender, [1-99)\}\).

To find the next refinement, we compute the Score for each of ANY\_Edu, ANY\_Gender, and [1-99). Table 7.2 shows the masked data after performing the following refinements in order:

+   [1-99) \(\rightarrow\) {[1-37), [37-99)}
+   ANY\_Edu \(\rightarrow\) {Secondary, University}
+   Secondary \(\rightarrow\) {JuniorSec., Senior Sec.}
+   Senior Sec. \(\rightarrow\) {11th, 12th}
+   University \(\rightarrow\) {Bachelors, Grad School}.

After performing the refinements, the \(a(gid)\) counts in the masked table are:

+   \(a(\langle Junior Sec., ANY\_Gender\rangle) = 7\)
+   \(a(\langle 11th, ANY\_Gender\rangle) = 5\)
+   \(a(\langle 12th, ANY\_Gender\rangle) = 4\)
+   \(a(\langle Bachelors, ANY\_Gender\rangle) = 10\)
+   \(a(\langle Grad School, ANY\_Gender\rangle) = 8\)
+   \(a(\langle ANY\_Grad, [1-37)\rangle) = 7 + 5 = 12\)
+   \(a(\langle ANY\_Gender, [37-99)\rangle) = 4 + 10 + 8 = 22\) .

The solution set \(uCut_t\) is:

+   {JuniorSec., 11th, 12th, Bachelors, GradSchool, ANY\_Gender, [1-37), [37-99)}.