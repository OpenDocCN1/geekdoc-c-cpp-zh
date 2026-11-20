```
25 private JTextField idField; // textfield to display player's mark
26 private JTextArea displayArray; // JTextArea to display output
27 private JPanel boardPanel; // panel for tic-tac-toe board
28 private JPanel panel2; // panel to hold board
29 private Square[][] board; // tic-tac-toe board
30
31 private Square currentSquare; // current square
32 private Socket connection; // connection to server
33 private Scanner input; // input from server
34 private PrintWriter output; // output to server
35 private String ticTacToeHost; // host name for server
36 private String myMark; // this client's mark
37 private boolean myTurn; // determines which client's turn it is
38 private final String X_MARK = "X"; // mark for first client
39 private final String O_MARK = "O"; // mark for second client
40
41 // set up user-interface and board
42 public TicTacToeClient( String host )
43 {
44 ticTacToeHost = host; // set name of server
45 displayArea = new JTextArea( 4, 30 ); // set up JTextArea
46 displayArea.setEditable( false );
47 add( new JScrollPane( displayArea ), BorderLayout.SOUTH );
48
49 boardPanel = new JPanel(); // set up panel for squares in board
50 boardPanel.setLayout( new GridLayout( 3, 3, 0, 0 ) );
51
52 board = new Square[ 3 ][ 3 ]; // create board
53
54 // loop over the rows in the board
55 for ( int row = 0; row < board.length; row++ )
56 {
57 // loop over the columns in the board
58 for ( int column = 0; column < board[ row ].length; column++ )
59 {
60 // create square
61 board[ row ][ column ] = new Square( ' ', row * 3 + column );
62 boardPanel.add( board[ row ][ column ] ); // add square
63 } // end inner for
64 } // end outer for
65
66 idField = new JTextField(); // set up textfield
67 idField.setEditable( false );
68 add( idField, BorderLayout.NORTH );
69
70 panel2 = new JPanel(); // set up panel to contain boardPanel
71 panel2.add( boardPanel, BorderLayout.CENTER ); // add board panel
72 add( panel2, BorderLayout.CENTER ); // add container panel
73
74 setSize( 300, 225 ); // set size of window
75 setVisible( true ); // show window
76
77 startClient();
78 } // end TicTacToeClient constructor
```