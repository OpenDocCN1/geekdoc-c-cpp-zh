```
// implement edit here

}
}
```

If the requestCode is the same value as the adapter.getItemCount() method, that means that the user is adding a new card. This is where the new Card will be added and the name and color are passed to the addCard() method of the adapter to add the Card. Here is the addCard() method of the SampleMaterialAdapter class:

```
public void addCard(String name, int color) {
    Card card = new Card();
    card.setName(name);
    card.setColorResource(color);
    card.setId(getItemCount());
    cardsList.add(card);
    ((SampleMaterialActivity) context).doSmoothScroll(getItemCount());
    notifyItemInserted(cardsList.size());
}
```

This method simply creates a new Card data object, sets the name, the color, and the id, adds the Card to the cardsList, and then executes the doSmoothScroll() method of the calling SampleMaterialActivity context. This passes in the result of getItemCount() to determine where in the list to scroll to, and then calls the notifyItemInserted() method of the RecyclerView.Adapter class to update the RecyclerView and inform the View that a new item has been inserted. The doSmoothScroll() method then smoothly scrolls the RecyclerView list to the newly inserted item. Here is the doSmoothScroll() method implementation of the SampleMaterialActivity class:

```
public void doSmoothScroll(int position) {
    recyclerView.smoothScrollToPosition(position);
}
```

This code calls the smoothScrollToPosition() method of the recyclerView object, passing in the appropriate position to scroll in to the list.

To perform the circular reveal animation on the View, override the onViewAttachedToWindow() method of the SampleMaterialAdapter class, which provides access to the ViewHolder and then passes the itemView into the animateCircularReveal() method as shown here:

```
@Override
public void onViewAttachedToWindow(ViewHolder viewHolder) {
```