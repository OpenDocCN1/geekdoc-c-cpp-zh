(d) Register a signal handler for the destroy signal. The **destroy** signal is received whenever we try to close the window. The handler for the **destroy** signal should perform cleanup activities and then shut down the application. GTK provides a ready-made function called `gtk_main_quit()` that does this job. We only need to associate this function with the destroy signal. This can be achieved using the `g_signal_connect()` function. The first parameter of this function is the pointer to the widget for which destroy signal handler has to be registered. The second parameter is a string that specifies the name of the signal. The third parameter is the address of the signal handler routine. We have not used the fourth parameter.

(e) Resize the window to the desired size using the `gtk_widget_set_size_request()` function. The second and the third parameters specify the height and the width of the window, respectively.

(f) Display the window on the screen using the function `gtk_widget_show()`.

(g) Wait in a loop to receive events for the window. This can be accomplished using the `gtk_main()` function.

How about another program that draws a few shapes in the window? Here is the program...

```
/* myshapes.c */
# include <gtk/gtk.h>

int expose_event ( GtkWidget *widget, GdkEventExpose *event )
{
    GdkGC *p ;
    GdkPoint arr [ 5 ] = { 250, 150, 250, 300, 300, 350, 400, 300, 320, 190
    };

    p = gdk_gc_new ( widget -> window ) ;
    gdk_draw_line ( widget -> window, p, 10, 10, 200, 10 ) ;
    gdk_draw_rectangle ( widget -> window, p, TRUE, 10, 20, 200, 100 ) ;
    gdk_draw_arc ( widget -> window, p, TRUE, 200, 10, 200, 200,
    315 * 64, 90 * 64 ) ;
    gdk_draw_polygon ( widget -> window, p, TRUE, arr, 5 ) ;
    /* True - fill */
    gdk_gc_unref ( p ) ;
```