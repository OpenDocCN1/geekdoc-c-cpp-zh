In step 2, you store the character B into the ch field of the new cell, which leaves the following configuration:

![](bbox=[0.172, 0.176, 0.683, 0.306])

In step 3, you copy the link field from the cell whose address appears in the cursor field into the link field of the new cell. That link field points to the cell containing C, so the resulting diagram looks like this:

![](bbox=[0.172, 0.402, 0.683, 0.525])

In step 4, you change the link field in the current cell addressed by the cursor so that it points to the newly allocated cell, as follows:

![](bbox=[0.172, 0.61, 0.683, 0.73])

Note that the buffer now has the correct contents. If you follow the arrows from the dummy cell at the beginning of the buffer, you encounter the cells containing A, B, C, and D, in order along the path.