```
}
}
}
And here is the deleteCard() method of the SampleMaterialAdapter class:
public void deleteCard(View view, int list_position) {
animateCircularDelete(view, list_position);
}
```

# Summary

This chapter introduced material design and showed you how to add the material theme and the material support libraries to your application. In addition, you also learned how to implement a circular reveal animation and scene transitions between activities. Further, you learned how to implement a CardView, a RecyclerView, RecyclerView.Adapter, and the RecyclerView.ViewHolder. You are now equipped for developing material Android applications.

# Quiz Questions

+   1. How do you add the CardView support library to your application?
+   2. What attribute is used for defining a transition on a View within a layout?
+   3. What Activity class should you extend from when implementing material applications?
+   4. What method should you override for determining the size of a RecyclerView.Adapter?
+   5. True or false: you should override the getId() method of the RecyclerView.Adapter to determine the position of the item in the list.
+   6. How do you bind data to a RecyclerView?

# Exercises

+   1. To learn more about what Google defines as material design, read through the material design specification found here: http://www.google.com/design/spec/material-design/introduction.html.
+   2. Read through the RecyclerView documentation found here to become familiar with all the classes available for use with the RecyclerView: http://d.android.com/reference/android/support/v7/widget/RecyclerView.html.
+   3. Modify the SampleMaterial application to support fragments, where adding and editing occurs within a Fragment.