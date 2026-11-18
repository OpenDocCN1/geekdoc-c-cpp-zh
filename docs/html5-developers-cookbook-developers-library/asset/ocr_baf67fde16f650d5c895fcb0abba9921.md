The user then drops the note onto the board, and the dropHandler function will be called. The first thing you do in the drop handler is negate the default behavior of the browser by calling preventDefault on the event. This will allow you to control the behavior of the drop action in the browser. The script then gets the element ID from the data store, creates a new image, sets the source, and does some calculations to set the position of the new image on the board. Note that the positioning will work in only some browsers such as Chrome based on the positioning methods available, but this is not critical to the example. Once the image is created and positioned, you then append the image to the board div, resulting in a copy of the note image. This is a simple example of the drag-and-drop functionality. In the next recipe, you will incorporate these concepts with other drag-and-drop events to have much more control over the drag-and-drop experience.

# ADVANCED RECIPE:
Leveraging Events and dataTransfer

In the previous recipe, you used just the essentials of the drag and drop API to catch an image being dropped onto an area and make a new image to be added to the area. The drag and drop API interface provides several other events besides the basic drag-and-drop events to allow you to control both the drag and drop behaviors. With these events, you can control behaviors such as the type of items that can be dragged along with where they can be dropped. The following are the other events that drag and drop API produces:

+   - dragstart: The drag operation has started on a draggable object.
+   - drag: The object is being moved.
+   - dragenter: A drag operation enters into an available dropzone.
+   - dragleave: A game operation leaves an available dropzone.
+   - dragover: An object is being dragged over an available dropzone.
+   - drop: An object is released onto an available dropzone.
+   - dragend: A drag operation on a draggable object has ended.

In this recipe, you will employ the drag and drop API to create the mathematical game commonly referred to as the Towers of Hanoi and created by mathematician Édouard Lucas in 1883 (you can find more on the history of the game on Wikipedia at http://en.wikipedia.org/wiki/Tower_of_Hanoi). The basic rules are that you have three posts, with the leftmost post containing a series of disks stacked from largest to smallest. The number of the disks can vary between different boards. The goal is to move the stack to the rightmost post, moving one disk at a time and only onto either an empty post or a post with a larger disk than the one being moved. We will use the drag and drop API events and dataTransfer object to create this game, making sure to enforce the rules of play.