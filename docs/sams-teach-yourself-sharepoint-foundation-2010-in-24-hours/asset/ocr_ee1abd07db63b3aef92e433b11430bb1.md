Here we can ignore the count of location and just do the first and the last item in that list and then do another review:

+   1. Use the usual (by now) technique to get the Location field into the Details section and move it to the top of the section positioned to the right of the end of the Purpose field in the section above.

+   2. Use the usual (by now) technique to get the Number of Staff field into the details section, but do not delete the label; move both the label and the field to the top of the section positioned to the right of the end of the Location field that was just added.

+   3. Reduce the size of the Details section so that it has space for just this one line.

The report now looks like (in extract) Figure 20.15.

![](bbox=[0.05, 0.4, 0.75, 0.5])

The final part of the report we cover in the book is the addition of the line giving the totals for Marketing (and all the other Purpose sections) of the number of staff. These go in the Purpose Footer section and will normally consist not only of a total, but also some text including the name of the Purpose. So Total for Marketing = 70 for instance.

Here's one way to do this:

+   1. Use the usual technique and add the Any field to Details.

+   2. Move the field to the Purpose Footer section and right-click (see Figure 20.13).

+   3. Click Build Events at the top of the pop-up menu.

+   4. Select Expression Builder from the new pop-up.

Now to build up Total for Marketing = 70, you need to specify four different parts of this expression:

+   a. A text string Total For

+   b. The contents of a field (Purpose)

+   c. A text string =

+   d. A sum