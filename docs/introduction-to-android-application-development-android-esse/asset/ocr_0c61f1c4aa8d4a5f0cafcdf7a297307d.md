```
(Continued)
super.onViewAttachedToWindow(viewHolder);
animateCircularReveal(viewHolder.itemView);
}
```

Figure 12.5 shows a series of screenshots representing what the animation might look like as it executes.

# Viewing/Editing a Card

Now that you can add a Card, you should also know how to view and edit a Card. To view a Card, you must set an OnClickListener on the itemView of the ViewHolder. Here is the OnClickListener of the itemView:

```
itemView.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
Pair<View, String> p1 = Pair.create((View) initial,
```

![](bbox=[0.23, 0.44, 0.82, 0.91])

Figure 12.5 Adding and processing the result and inserting the new card.