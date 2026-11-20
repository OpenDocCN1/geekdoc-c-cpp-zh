# Event Driven programming

Having understood the mechanism of signal processing let us now see how signaling is used in Linux-based libraries to create event driven GUI programs. As you know, in a GUI program events occur typically when we click on the window, type a character, close the window, repaint the window, etc. We have chosen the GTK library version 2.0 to create the GUI applications. Here, GTK stands for Gimp's Tool Kit. Given below is the first program that uses this Tool Kit to create a window on the screen.

```
/* mywindow.c */
# include <gtk/gtk.h>

int main ( int argc, char *argv[] )
{
	GtkWidget *p ;
	gtk_init ( &argc, &argv ) ;
	p = gtk_window_new ( GTK_WINDOW_TOPLEVEL ) ;
	gtk_window_set_title ( p , "Sample Window" ) ;
	g_signal_connect ( p , "destroy", gtk_main_quit, NULL ) ;
	gtk_widget_set_size_request ( p, 300, 300 ) ;
	gtk_widget_show ( p ) ;
	gtk_main( ) ;
	return 0 ;
}
```

We need to compile this program as follows:

```
$ gcc mywindow.c 'pkg-config gtk+-2.0 --cflags --libs'
```

Here we are compiling the program ‘mywindow.c’ and then linking it with the necessary libraries from GTK. Note the quotes that we have used in the command. Here we are using the program ‘pkg-config’, which can be obtained from www.freedesktop.org. This program reads the .pc which comes with GTK to determine what compiler switches are needed to compile programs that use GTK. --cflags will output a list of include directories for the compiler to look in, and --libs will output the list of libraries for the compiler to link with and the directories to find them in.

Figure 23.1 shows the output of the program.