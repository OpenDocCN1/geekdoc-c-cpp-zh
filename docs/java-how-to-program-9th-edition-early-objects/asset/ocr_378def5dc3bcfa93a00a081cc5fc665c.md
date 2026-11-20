```
19
20	if ( result == JFileChooser.APPROVE_OPTION ) // user chose a file
21	{
22		URL mediaURL = null;
23
24		try
25		{
26			// get the file as URL
27			mediaURL = fileChooser.getSelectedFile().toURI().toURL();
28		} // end try
29		catch ( MalformedURLException malformedURLException )
30		{
31			System.err.println( "Could not create URL for the file" );
32		} // end catch
33
34		// if mediaURL != null ) // only display if there is a valid URL
35		if ( mediaURL != null )
36		{
37			JFrame mediaTest = new JFrame( "Media Tester" );
38			mediaTest.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
39
40			MediaPanel mediaPanel = new MediaPanel( mediaURL );
41			mediaTest.add( mediaPanel );
42
43			mediaTest.setSize( 300, 300 );
44			mediaTest.setVisible( true );
45		} // end inner if
46	} // end outer if
47 } // end class MediaTest
```

![](bbox=[0.13, 0.56, 0.87, 0.83])

Fig. 24.10 | Test application that creates a MediaPanel from a user-selected file. (Part 2 of 2.)

Method main (lines 12–46) assigns a new JFileChooser to local variable fileChooser (line 15), shows an open file dialog (line 18) and assigns the return value to result. Line 20 checks result to determine whether the user chose a file. To create a