can use the DOM representation of the component’s view to check if the artist was properly rendered.

We do that by getting the `nativeElement` property of the `DebugElement` with the line `fixture.debugElement.nativeElement`.

In our assertions, we expect to see H1 tag containing the artist’s name, in our case the string ARTIST NAME (because of our artist fixture above).

To check those conditions, we use the `NativeElement`’s `querySelector` method. This method will return the first element that matches the provided CSS selector.

For the H1 we check that the text is indeed `ARTIST NAME` and for the image, we check its `src` property is `IMAGE 1`.

With this, we are done testing the `ArtistComponent` class.

# Testing Forms

To write form tests, let’s use the `DemoFormWithEventsComponent` component we created back in the Forms chapter. This example is a good candidate because it uses a few features of Angular’s forms:

+   - it uses a FormBuilder
+   - has validations
+   - handles events

As a reminder, here’s the full code for that class: