
126
127 maxTextField.setHorizontalAlignment(
128 JTextField.CENTER );
129 maxTextField.setEditable( false );
130 navigatePanel.add( maxTextField );
131 navigatePanel.add( Box.createHorizontalStrut( 10 ) );
132
133 nextButton.setText( "Next" );
134 nextButton.setEnabled( false );
135 nextButton.addActionListener(
136 new ActionListener()
137 {
138 public void actionPerformed( ActionEvent evt )
139 {
140 nextButtonActionPerformed( evt );
141 } // end method actionPerformed
142 // end anonymous inner class
143 ); // end call to addActionListener
144
145 navigatePanel.add( nextButton );
146 add( navigatePanel );
147
148 displayPanel.setLayout( new GridLayout( 5, 2, 4, 4 ) );
149
150 idLabel.setText( "Address ID:" );
151 displayPanel.add( idLabel );
152
153 idTextField.setEditable( false );
154 displayPanel.add( idTextField );
155
156 firstNameLabel.setText( "First Name:" );
157 displayPanel.add( firstNameLabel );
158 displayPanel.add( firstNameTextField );
159
160 lastNameLabel.setText( "Last Name:" );
161 displayPanel.add( lastNameLabel );
162 displayPanel.add( lastNameTextField );
163
164 emailLabel.setText( "Email:" );
165 displayPanel.add( emailLabel );
166 displayPanel.add( emailTextField );
167
168 phoneLabel.setText( "Phone Number:" );
169 displayPanel.add( phoneLabel );
170 displayPanel.add( phoneTextField );
171 add( displayPanel );
172
173 queryPanel.setLayout(
174 new BoxLayout( queryPanel, BoxLayout.X_AXIS ) );
175
176 queryPanel.setBorder( BorderFactory.createTitledBorder(
177 "Find an entry by last name:" ) );
178 queryLabel.setText( "Last Name:" );
179 queryPanel.add( Box.createHorizontalStrut( 5 ) );
180 queryPanel.add( queryLabel );
181 queryPanel.add( Box.createHorizontalStrut( 10 ) );
182 queryPanel.add( queryTextField );
183 queryPanel.add( Box.createHorizontalStrut( 10 ) );
184
185 queryButton.setText( "Find" );
186 queryButton.addActionListener(
187 new ActionListener()
188 {
189 public void actionPerformed( ActionEvent evt )
190 {
191 queryButtonActionPerformed( evt );
192 // end method actionPerformed
193 // end anonymous inner class
194 }; // end call to addActionListener
195
196 queryPanel.add( queryButton );
197 queryPanel.add( Box.createHorizontalStrut( 5 ) );
198 add( queryPanel );
199
200 browseButton.setText( "Browse All Entries" );
201 browseButton.addActionListener(
202 new ActionListener()
203 {
204 public void actionPerformed( ActionEvent evt )
205 {
206 browseButtonActionPerformed( evt );
207 // end method actionPerformed
208 // end anonymous inner class
209 }; // end call to addActionListener
210
211 add( browseButton );
212
213 insertButton.setText( "Insert New Entry" );
214 insertButton.addActionListener(
215 new ActionListener()
216 {
217 public void actionPerformed( ActionEvent evt )
218 {
219 insertButtonActionPerformed( evt );
220 // end method actionPerformed
221 // end anonymous inner class
222 }; // end call to addActionListener
223
224 addWindowListener(
225 new WindowAdapter()
226 {
227 public void windowClosing( WindowEvent evt )
228 {
229 personQueries.close(); // close database connection
System.exit( 0 ); // end method windowClosing
} // end anonymous inner class
} // end call to addWindowListener
setVisible( true );
} // end no-argument constructor
// handles call when previousButton is clicked
private void previousButtonActionPerformed( ActionEvent evt )
{
   currentEntryIndex--;
   if ( currentEntryIndex < 0 )
      currentEntryIndex = numberOfEntries - 1;
   indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
   indexTextFieldActionPerformed( evt );
} // end method previousButtonActionPerformed
// handles call when nextButton is clicked
private void nextButtonActionPerformed( ActionEvent evt )
{
   currentEntryIndex++;
   if ( currentEntryIndex == numberOfEntries )
      currentEntryIndex = 0;
   indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
   indexTextFieldActionPerformed( evt );
} // end method nextButtonActionPerformed
// handles call when queryButton is clicked
private void queryButtonActionPerformed( ActionEvent evt )
{
   results =
   personQueries.getPeopleByLastName( queryTextField.getText() );
   numberOfEntries = results.size();
   if ( numberOfEntries != 0 )
   {
      currentEntryIndex = 0;
      currentEntry = results.get( currentEntryIndex );
      idTextField.setText( "" + currentEntry.getAddressID() );
      firstNameTextField.setText( currentEntry.getFirstName() );
      lastNameTextField.setText( currentEntry.getLastName() );
      emailTextField.setText( currentEntry.getEmail() );
      phoneTextField.setText( currentEntry.getPhoneNumber() );
      maxTextField.setText( "" + numberOfEntries );
      indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
      nextButton.setEnabled( true );
      previousButton.setEnabled( true );
   } // end if
else
   browseButtonActionPerformed( evt );
} // end method queryButtonActionPerformed

// handles call when a new value is entered in indexTextField
private void indexTextFieldActionPerformed( ActionEvent evt )
{
   currentEntryIndex =
      ( Integer.parseInt( indexTextField.getText() ) - 1 );

   if ( numberOfEntries != 0 && currentEntryIndex < numberOfEntries )
   {
      currentEntry = results.get( currentEntryIndex );
      idTextField.setText( "" + currentEntry.getAddressID() );
      firstNameTextField.setText( currentEntry.getFirstName() );
      lastNameTextField.setText( currentEntry.getLastName() );
      emailTextField.setText( currentEntry.getEmail() );
      phoneTextField.setText( currentEntry.getPhoneNumber() );
      maxTextField.setText( "" + numberOfEntries );
      indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
   } // end if
} // end method indexTextFieldActionPerformed

// handles call when browseButton is clicked
private void browseButtonActionPerformed( ActionEvent evt )
{
   try
   {
      results = personQueries.getAllPeople();
      numberOfEntries = results.size();

      if ( numberOfEntries != 0 )
      {
         currentEntryIndex = 0;
         currentEntry = results.get( currentEntryIndex );
         idTextField.setText( "" + currentEntry.getAddressID() );
         firstNameTextField.setText( currentEntry.getFirstName() );
         lastNameTextField.setText( currentEntry.getLastName() );
         emailTextField.setText( currentEntry.getEmail() );
         phoneTextField.setText( currentEntry.getPhoneNumber() );
         maxTextField.setText( "" + numberOfEntries );
         indexTextField.setText( "" + ( currentEntryIndex + 1 ) );
         nextButton.setEnabled( true );
      } // end if

   } // end try
   catch ( Exception e )
   {
      e.printStackTrace();
   } // end catch
} // end method browseButtonActionPerformed

// handles call when insertButton is clicked
private void insertButtonActionPerformed( ActionEvent evt )
{
   int result = personQueries.addPerson( firstNameTextField.getText(),
      lastNameTextField.getText(), emailTextField.getText(),
      phoneNumberTextField.getText() );

   if ( result == 1 )
   {
      JOptionPane.showMessageDialog( this, "Person added!",
         "Person added", JOptionPane.PLAIN_MESSAGE );
   }
   else
   {
      JOptionPane.showMessageDialog( this, "Person not added!",
         "Error", JOptionPane.PLAIN_MESSAGE );
   }

   browseButtonActionPerformed( evt );
} // end method insertButtonActionPerformed

// main method
public static void main( String args[] )
{
   new AddressBookDisplay();
} // end method main

- a) 初始地址簿屏幕。
  ![](img/7bdfb16b216e105fe58410de9f72b932_1262_0.png)
- b) 单击“浏览所有条目”的结果
  ![](img/7bdfb16b216e105fe58410de9f72b932_1262_1.png)
- c) 浏览到下一条目。
  ![](img/7bdfb16b216e105fe58410de9f72b932_1262_2.png)
- d) 查找姓氏为 Green 的条目。
  ![](img/7bdfb16b216e105fe58410de9f72b932_1262_3.png)
- e) 添加新条目并浏览到它之后。
  ![](img/7bdfb16b216e105fe58410de9f72b932_1263_0.png)

图 28.32 | 一个简单的地址簿。（第 9 部分，共 9 部分。）

要向 AddressBook 数据库中添加新条目，用户可以在 JTextField 中输入名、姓、电子邮件和电话号码（AddressID 将自动递增），然后单击“插入新条目”JButton。将调用 insertButtonActionPerformed 处理程序（第 338–352 行）。第 340–342 行在 PersonQueries 对象上调用 addPerson 方法，以将新条目添加到数据库中。第 351 行调用 browseButtonActionPerformed，以获取地址簿中更新后的人员集合并相应地更新 GUI。然后，用户可以通过单击“上一条目”JButton 或“下一条目”JButton 来查看不同的条目，这将分别导致对 previousButtonActionPerformed 方法（第 241–250 行）或 nextButtonActionPerformed 方法（第 253–262 行）的调用。或者，用户可以在 JTextField 中输入一个数字并按 Enter 键来查看特定条目。这将导致对 indexTextFieldActionPerformed 方法（第 290–306 行）的调用，以显示指定的记录。

## 28.12 存储过程

许多数据库管理系统可以在数据库中存储单个或一组 SQL 语句，以便访问该数据库的程序可以调用它们。这种命名的 SQL 语句集合称为存储过程。JDBC 使程序能够使用实现 CallableStatement 接口的对象来调用存储过程。CallableStatement 可以接收通过从 PreparedStatement 接口继承的方法指定的参数。此外，CallableStatement 可以指定输出参数，存储过程可以在其中放置返回值。CallableStatement 接口包括用于指定存储过程中的哪些参数是输出参数的方法。该接口还包括用于获取从存储过程返回的输出参数值的方法。

> 可移植性提示 28.6 虽然调用存储过程的语法在不同的数据库管理系统中有所不同，但 CallableStatement 接口为指定存储过程的输入和输出参数以及调用存储过程提供了统一的接口。
