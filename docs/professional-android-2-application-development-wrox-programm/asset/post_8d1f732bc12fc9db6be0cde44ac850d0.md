
When you design a user interface it’s important to balance raw aesthetics and usability. With the power to create your own custom controls comes the temptation to rebuild all your controls from scratch. Resist that urge. The standard Views will be familiar to users from other Android applications and will update in line with new platform releases. On small screens, with users often paying limited attention, familiarity can often provide better usability than a slightly shinier control.

The best approach to use when creating a new View depends on what you want to achieve:

- Modify or extend the appearance and/or behavior of an existing control when it already supplies the basic functionality you want. By overriding the event handlers and onDraw, but still calling back to the superclass’s methods, you can customize a View without having to reimplement its functionality. For example, you could customize a TextView to display a set number of decimal points.
- Combine Views to create atomic, reusable controls that leverage the functionality of several interconnected Views. For example, you could create a dropdown combo box by combining a TextView and a Button that displays a floating ListView when clicked.
- Create an entirely new control when you need a completely different interface that you can’t get by changing or combining existing controls.

## Modifying Existing Views

The toolbox includes Views that provide many common UI requirements, but the controls are necessarily generic. By customizing these basic Views you avoid reimplementing existing behavior while still tailoring the user interface, and functionality, to your application’s needs.

To create a new View based on an existing control, create a new class that extends it, as shown in Listing 4-5.

```
LISTING 4-5: Extending TextView

import android.content.Context;
import android.util.AttributeSet;
import android.widget.TextView;

public class MyTextView extends TextView {
	public MyTextView(Context context, AttributeSet attrs, int defStyle)
	{
		super(context, attrs, defStyle);
	}

	public MyTextView(Context context) {
		super(context);
	}

	public MyTextView(Context context, AttributeSet attrs) {
		super(context, attrs);
	}
}
```

To override the appearance or behavior of your new View, override and extend the event handlers associated with the behavior you want to change.

In the following extension of the Listing 4-5 code, the onDraw method is overridden to modify the View's appearance, and the onKeyDown handler is overridden to allow custom key-press handling.

```
public class MyTextView extends TextView {

    public MyTextView (Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
    }

    public MyTextView (Context context) {
        super(context);
    }

    public MyTextView (Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    @Override
    public void onDraw(Canvas canvas) {
        [ ... Draw things on the canvas under the text ... ]

        // Render the text as usual using the TextView base class.
        super.onDraw(canvas);

        [ ... Draw things on the canvas over the text ... ]
    }

    @Override
    public boolean onKeyDown(int KeyCode, KeyEvent keyEvent) {
        [ ... Perform some special processing ... ]
        [ ... based on a particular key press ... ]

        // Use the existing functionality implemented by
        // the base class to respond to a key press event.
        return super.onKeyDown(keyCode, keyEvent);
    }
}
```

The event handlers available within Views are covered in more detail later in this chapter.

## Customizing Your To-Do List

The to-do list example from Chapter 2 uses TextView controls to represent each row in a List View. You can customize the appearance of the list by extending TextView and overriding the onDraw method.

In this example you'll create a new TodoListItemView that will make each item appear as if on a paper pad. When complete, your customized to-do list should look like Figure 4-1.

- 1. Create a new TodoListItemView class that extends TextView. Include a stub for overriding the onDraw method, and implement constructors that call a new init method stub.

```
package com.paad.todolist;

import android.content.Context;
import android.content.res.Resources;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.util.AttributeSet;
import android.widget.TextView;

public class TodoListItemView extends TextView {

    public TodoListItemView (Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
        init();
    }

    public TodoListItemView (Context context) {
        super(context);
        init();
    }

    public TodoListItemView (Context context, AttributeSet attrs) {
        super(context, attrs);
        init();
    }

    private void init() {
    }

    @Override
    public void onDraw(Canvas canvas) {
        // Use the base TextView to render the text.
        super.onDraw(canvas);
    }
}
```

![](img/5eb9f29342b60beb1c2227e9ed685767_127_0.png)

- 2. Create a new colors.xml resource in the res/values folder. Create new color values for the paper, margin, line, and text colors.

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="notepad_paper">#AAFPFFFF9</color>
    <color name="notepad_lines">#FF0000FF</color>
    <color name="notepad_margin">#90FF0000</color>
    <color name="notepad_text">#AA0000FF</color>
</resources>
```

- 3. Create a new dimen.xml resource file and add a new value for the paper's margin width.

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="notepad_margin">30dp</dimen>
</resources>
```

- 4. With the resources defined, you're ready to customize the TodoListItemView appearance. Create new resource instance variables to store the Paint objects you'll use to draw the paper background and margin. Also create variables for the paper color and margin width values.

Fill in the init method to get instances of the resources you created in the last two steps, and create the Paint objects.

```
private Paint marginPaint;
private Paint linePaint;
private int paperColor;
private float margin;

private void init() {
    // Get a reference to our resource table.
    Resources myResources = getResources();

    // Create the paint brushes we will use in the onDraw method.
    marginPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    marginPaint.setColor(myResources.getColor(R.color.notepad_margin));
    linePaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    linePaint.setColor(myResources.getColor(R.color.notepad_lines));

    // Get the paper background color and the margin width.
    paperColor = myResources.getColor(R.color.notepad_paper);
    margin = myResources.getDimension(R.dimen.notepad_margin);
}
```

- 5. To draw the paper, override onDraw and draw the image using the Paint objects you created in Step 4. Once you've drawn the paper image, call the superclass's onDraw method and let it draw the text as usual.

```
@Override
public void onDraw(Canvas canvas) {
    // Color as paper
    canvas.drawPaint(paperColor);

    // Draw ruled lines
    canvas.drawLine(0, 0, getMeasuredHeight(), 0, linePaint);
    canvas.drawLine(0, getMeasuredHeight(),
            getMeasuredWidth(), getMeasuredHeight(),
            linePaint);

    // Draw margin
    canvas.drawLine(margin, 0, margin, getMeasuredHeight(), marginPaint);

    // Move the text across from the margin
    canvas.save();
    canvas.translate(margin, 0);

    // Use the TextView to render the text.
    super.onDraw(canvas);
    canvas.restore();
}
```

- 6. That completes the TodoListItemView implementation. To use it in the To-Do List Activity you need to include it in a new layout and pass that layout in to the Array Adapter constructor.

Start by creating a new todoist_item.xml resource in the res/layout folder. It will specify how each of the to-do list items is displayed. For this example your layout need only consist of the new TodoListItemView, set to fill the entire available area.

```
<?xml version="1.0" encoding="utf-8"?>
<com.paad.todoist.TodoListItemView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:padding="10dp"
    android:scrollbars="vertical"
    android:textColor="@color/notepad_text"
    android:fadingEdge="vertical"
    />
```

- 7. Now open the ToDoList Activity class. The final step is to change the parameters passed in to the ArrayAdapter in onCreate. Replace the reference to the default android.R.layout.simple_list_item_1 with a reference to the new R.layout.todoist_item layout created in Step 6.

```
final ArrayList<String> todoItems = new ArrayList<String>();
int resID = R.layout.todoist_item;
final ArrayAdapter<String> aa = new ArrayAdapter<String>(this, resID,
    todoItems);
myListView.setAdapter(aa);
```

All code snippets in this example are part of the Chapter 4 Todo List project, available for download at Wrox.com.

## Creating Compound Controls

Compound controls are atomic, reusable Views that contain multiple child controls laid out and wired together.

When you create a compound control you define the layout, appearance, and interaction of the Views that it contains. You create compound controls by extending a ViewGroup (usually a layout). To create a new compound control choose the layout class that's most suitable for positioning the child controls, and extend it as shown in Listing 4-6.

```
LISTING 4-6: Creating a compound control

public class MyCompoundView extends LinearLayout {
    public MyCompoundView(Context context) {
        super(context);
    }
}
```
