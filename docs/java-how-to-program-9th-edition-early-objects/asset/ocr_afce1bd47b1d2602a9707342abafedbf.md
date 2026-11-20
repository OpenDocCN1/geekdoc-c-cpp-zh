```
```java
// default query retrieves all data from Authors table

static final String DEFAULT_QUERY = "SELECT * FROM Authors";

private ResultSetTableModel tableModel;
private JTextArea queryArea;

// create ResultSetTableModel and GUI
public DisplayQueryResults()
{
   super( "Displaying Query Results" );

   // create ResultSetTableModel and display database table
   try
   {
      // create TableModel for results of query SELECT * FROM Authors
      tableModel = new ResultSetTableModel( DATABASE_URL,
         USERNAME, PASSWORD, DEFAULT_QUERY );

      // set up JTextArea in which user types queries
      queryArea = new JTextArea( DEFAULT_QUERY, 3, 100 );
      queryArea.setWrapStyleWord( true );
      queryArea.setLineWrap( true );

      JScrollPane scrollPane = new JScrollPane( queryArea,
         ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
         ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER );

      // set up JButton for submitting queries
      JButton submitButton = new JButton( "Submit Query" );

      // create Box to manage placement of queryArea and
      // submitButton in GUI
      Box boxNorth = Box.createHorizontalBox();
      boxNorth.add( scrollPane );
      boxNorth.add( submitButton );

      // create JTable based on the tableModel
      JTable resultTable = new JTable( tableModel );

      JLabel filterLabel = new JLabel( "filter:" );
      final JTextField filterText = new JTextField();
      JButton filterButton = new JButton( "Apply Filter" );
      Box boxSouth = Box.createHorizontalBox();

      boxSouth.add( filterLabel );
      boxSouth.add( filterText );
      boxSouth.add( filterButton );

      // place GUI components on content pane
      add( boxNorth, BorderLayout.NORTH );
      add( new JScrollPane( resultTable ), BorderLayout.CENTER );
      add( boxSouth, BorderLayout.SOUTH );
```
```