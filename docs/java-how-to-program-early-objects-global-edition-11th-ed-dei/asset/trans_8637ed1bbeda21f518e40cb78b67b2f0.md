

## 24.9.3 类 PersonQueries

类 PersonQueries（图 24.32）管理地址簿应用程序的数据库连接，并创建用于与数据库交互的 PreparedStatements。第 17–19 行声明三个 PreparedStatement 变量。构造函数（第 22–47 行）在第 24–25 行连接到数据库。

```java
1 // Fig. 24.32: PersonQueries.java
2 // PreparedStatements used by the Address Book application.
3 import java.sql.Connection;
4 import java.sql.DriverManager;
5 import java.sql.PreparedStatement;
6 import java.sql.ResultSet;
7 import java.sql.SQLException;
8 import java.util.ArrayList;
9 import java.util.List;
10 import java.util.ArrayList;
11
12 public class PersonQueries {
13 private static final String URL = "jdbc:derby:AddressBook";
14 private static final String USERNAME = "deitel";
15 private static final String PASSWORD = "deitel";
16
17 private Connection connection; // manages connection
18 private PreparedStatement selectAllPeople;
19 private PreparedStatement selectPeopleByLastName;
20 private PreparedStatement insertNewPerson;
21
22 // constructor
23 public PersonQueries() {
24 try {
25 connection =
26 DriverManager.getConnection(URL, USERNAME, PASSWORD);
27
28 // create query that selects all entries in the AddressBook
29 selectAllPeople = connection.prepareStatement(
30 "SELECT * FROM Addresses ORDER BY LastName");
31
32 // create query that selects entries with last names
33 // that begin with the specified characters
34 selectPeopleByLastName = connection.prepareStatement(
35 "SELECT * FROM Addresses WHERE LastName LIKE ? " +
36 "ORDER BY LastName, FirstName");
37
38 // create insert that adds a new entry into the database
39 insertNewPerson = connection.prepareStatement(
40 "INSERT INTO Addresses " +
41 "(FirstName, LastName, Email, PhoneNumber) " +
42 "VALUES (?, ?, ?, ?)");
43 }
44 catch (SQLException sqlException) {
45 sqlException.printStackTrace();
46 }
System.exit(1);
}
}
// select all of the addresses in the database
public List<Person> getAllPeople() {
// executeQuery returns ResultSet containing matching entries
try (ResultSet resultSet = selectAllPeople.executeQuery()) {
List<Person> results = new ArrayList<Person>();

while (resultSet.next()) {
results.add(new Person(
resultSet.getInt("AddressID"),
resultSet.getString("FirstName"),
resultSet.getString("LastName"),
resultSet.getString("Email"),
resultSet.getString("PhoneNumber")));
}

return results;
}
catch (SQLException sqlException) {
sqlException.printStackTrace();
}

return null;
}
// select person by last name
public List<Person> getPeopleByLastName(String lastName) {
try {
selectPeopleByLastName.setString(1, lastName); // set last name
}
catch (SQLException sqlException) {
sqlException.printStackTrace();
return null;
}

// executeQuery returns ResultSet containing matching entries
try (ResultSet resultSet = selectPeopleByLastName.executeQuery()) {
List<Person> results = new ArrayList<Person>();

while (resultSet.next()) {
results.add(new Person(
resultSet.getInt("AddressID"),
resultSet.getString("FirstName"),
resultSet.getString("LastName"),
resultSet.getString("Email"),
resultSet.getString("PhoneNumber")));
}

return results;
}
}
98 catch (SQLException sqlException) {
99 sqlException.printStackTrace();
100 return null;
101 }
102 }
103
104 // add an entry
105 public int addPerson(String firstName, String lastName,
106 String email, String phoneNumber) {
107 // insert the new entry; returns # of rows updated
108 try {
109 // set parameters
110 insertNewPerson.setString(1, firstName);
111 insertNewPerson.setString(2, lastName);
112 insertNewPerson.setString(3, email);
113 insertNewPerson.setString(4, phoneNumber);
114
115 return insertNewPerson.executeUpdate();
116 }
117 catch (SQLException sqlException) {
118 sqlException.printStackTrace();
119 return 0;
120 }
121 }
122
123 // close the database connection
124 public void close() {
125 try {
126 connection.close();
127 }
128 catch (SQLException sqlException) {
129 sqlException.printStackTrace();
130 }
131 }
132
133 }
```

图 24.32 | 地址簿应用程序使用的 PreparedStatements。（第 1 部分，共 3 部分。）

图 24.32 | 地址簿应用程序使用的 PreparedStatements。（第 3 部分，共 3 部分）

创建 PreparedStatements：第 28–29 行调用 Connection 方法 prepareStatement 来创建 PreparedStatement，该语句选择 Addresses 表中的所有行，并先按姓氏再按名字排序。第 33–35 行创建带参数的 PreparedStatement selectPeopleByLastName。该语句使用 SQL LIKE 运算器按姓氏搜索 Addresses 表。? 字符指定姓氏参数——如您将看到，我们设置为此参数值的文本将以 % 结尾，因此数据库将返回以用户输入的字符开头的姓氏的条目。第 38–41 行创建带有四个参数的 PreparedStatement insertNewPerson，这四个参数分别表示新条目的名、姓、电子邮件地址和电话号码。再次注意，用于表示这些参数的 ? 字符。

### PersonQueries 方法 getAllPeople

方法 getAllPeople（第 50–71 行）通过调用方法 executeQuery 执行 PreparedStatement selectAllPeople（第 52 行），该方法返回包含与查询匹配的行的 ResultSet（在此例中，即 addresses 表中的所有行）。第 55–62 行将查询结果放入 ArrayList<Person> 中，并在第 64 行将其返回给调用者。

### PersonQueries 方法 getPeopleByLastName

方法 getPeopleByLastName（第 74–102 行）使用 PreparedStatement 方法 setString 设置 selectPeopleByLastName 的参数（第 76 行）。然后，第 84 行执行查询，第 87–94 行将查询结果放入 ArrayList<Person> 中。第 96 行将 ArrayList 返回给调用者。

### PersonQueries 方法 addPerson 和 close

方法 addPerson（第 105–122 行）使用 PreparedStatement 方法 setString（第 111–114 行）为 insertNewPerson PreparedStatement 设置参数。第 116 行使用 PreparedStatement 方法 executeUpdate 通过插入新记录来更新数据库。该方法返回一个整数，指示在数据库中更新（或插入）的行数。方法 close（第 125–132 行）仅关闭数据库连接。

## 24.9.4 AddressBook GUI

图 24.33 显示了应用程序的 GUI（在 AddressBook.fxml 中定义），并标记了其 fx:id。此处仅指出关键元素及其事件处理程序方法，您将在类 AddressBookController（图 24.34）中看到这些方法。要了解完整的布局详细信息，请在 Scene Builder 中打开 AddressBook.fxml。GUI 的主布局是 BorderPane。控制器类定义了三个事件处理方法：

- addEntryButtonPressed 在按下 Add Entry 按钮时调用。
- findButtonPressed 在按下 Find 按钮时调用。
- browseAllButtonPressed 在按下 Browse All 按钮时调用。

![](img/4280821619cd5e3c795c4b5e26f298e0_1146_0.png)

## 24.9.5 类 AddressBookController

类 AddressBookController（图 24.34）使用 PersonQueries 对象与数据库交互。此处不显示 JavaFX Application 子类（位于 AddressBook.java 中），因为它执行您之前见过的相同任务，即加载应用程序的 FXML GUI 并初始化控制器。

```java
// Fig. 24.34: AddressBookController.java
// Controller for the AddressBook app
import java.util.List;
import javafx.application.Platform;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.control.Alert;
import javafx.scene.control.Alert.AlertType;
import javafx.scene.control.ListView;
import javafx.scene.control.TextField;

public class AddressBookController {
   @FXML private ListView<Person> listView; // displays contact names
   @FXML private TextField firstNameTextField;
   @FXML private TextField lastNameTextField;
   @FXML private TextField emailTextField;
   @FXML private TextField phoneTextField;
   @FXML private TextField findByLastNameTextField;

   // interacts with the database
   private final PersonQueries personQueries = new PersonQueries();

   // stores list of Person objects that results from a database query
   private final ObservableList<Person> contactList =
      FXCollections.observableArrayList();

   // populate listView and set up listener for selection events
   public void initialize() {
      listView.setItems(contactList); // bind to contactList
      getAllEntries(); // populates contactList, which updates listView

      // when ListView selection changes, display selected person's data
      listView.getSelectionModel().selectedItemProperty().addListener(
         (observableValue, oldValue, newValue) -> {
            displayContact(newValue);
         }
      );
   }

   // get all the entries from the database to populate contactList
   private void getAllEntries() {
      contactList.setAll(personQueries.getAllPeople());
   }
}
```

