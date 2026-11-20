```
70 // set the city
71 public void setCity( String city )
72 {
73 this.city = city;
74 } // end method setCity
75
76 // get the state
77 public String getState()
78 {
79 return state;
80 } // end method getState
81
82 // set the state
83 public void setState( String state )
84 {
85 this.state = state;
86 } // end method setState
87
88 // get the zipcode
89 public String getZipcode()
90 {
91 return zipcode;
92 } // end method getZipcode
93
94 // set the zipcode
95 public void setZipcode( String zipcode )
96 {
97 this.zipcode = zipcode;
98 } // end method setZipcode
99
100 // return a ResultSet of entries
101 public ResultSet getAddresses() throws SQLException
102 {
103 // check whether DataSource was injected by the server
104 if ( dataSource == null )
105 throw new SQLException( "Unable to obtain DataSource" );
106
107 // obtain a connection from the connection pool
108 Connection connection = dataSource.getConnection();
109
110 // check whether connection was successful
111 if ( connection == null )
112 throw new SQLException( "Unable to connect to DataSource" );
113
114 try
115 {
116 // create a PreparedStatement to insert a new address book entry
117 PreparedStatement getAddresses = connection.prepareStatement(
118 "SELECT FIRSTNAME, LASTNAME, STREET, CITY, STATE, ZIP " +
119 "FROM ADDRESSES ORDER BY LASTNAME, FIRSTNAME" );
120
121 CachedRowSet rowSet = new com.sun.rowset.CachedRowSetImpl();
```