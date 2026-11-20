

```java
selectFirstEntry();
}

// select first item in listView
private void selectFirstEntry() {
    listView.getSelectionModel().selectFirst();
}

// display contact information
private void displayContact(Person person) {
    if (person == null) {
        firstNameTextField.setText(person.getFirstName());
        lastNameTextField.setText(person.getLastName());
        emailTextField.setText(person.getEmail());
        phoneTextField.setText(person.getPhoneNumber());
    }
    else {
        firstNameTextField.clear();
        lastNameTextField.clear();
        emailTextField.clear();
        phoneTextField.clear();
    }
}

// add a new entry
@FXML
void addEntryButtonPressed(ActionEvent event) {
    int result = personQueries.addPerson(
        firstNameTextField.getText(), lastNameTextField.getText(),
        emailTextField.getText(), phoneTextField.getText());

    if (result == 1) {
        displayAlert(AlertType.INFORMATION, "Entry Added",
            "New entry successfully added.");
    } else {
        displayAlert(AlertType.ERROR, "Entry Not Added",
            "Unable to add entry.");
    }
    getAllEntries();
}

// find entries with the specified last name
@FXML
void findButtonPressed(ActionEvent event) {
    List<Person> people = personQueries.getPeopleByLastName(
        findByLastNameTextField.getText() + "%");

    if (people.size() > 0) { // display all entries
        contactList.setAll(people);
        selectFirstEntry();
    } else {
        displayAlert(AlertType.INFORMATION, "Lastname Not Found",
            "There are no entries with the specified last name.");
    }
}

// browse all the entries
@FXML
void browseAllButtonPressed(ActionEvent event) {
    getAllEntries();
}

// display an Alert dialog
private void displayAlert(
    AlertType type, String title, String message) {
    Alert alert = new Alert(type);
    alert.setTitle(title);
    alert.setContentText(message);
    alert.showAndWait();
}
```

### a) 初始通讯录屏幕显示条目

![](img/4280821619cd5e3c795c4b5e26f298e0_1149_0.png)

### b) 查看 Green, Mike 的条目

![](img/4280821619cd5e3c795c4b5e26f298e0_1149_1.png)

图 24.34 | AddressBook 应用的控制器。（第 3 部分，共 4 部分。）

### c) 为 Sue Green 添加新条目。

![](img/4280821619cd5e3c795c4b5e26f298e0_1150_0.png)

### d) 搜索以 Gr 开头的姓氏。

![](img/4280821619cd5e3c795c4b5e26f298e0_1150_1.png)

### e) 单击 **浏览所有** 返回完整列表

![](img/4280821619cd5e3c795c4b5e26f298e0_1150_2.png)

### 图 24.34 | AddressBook 应用的控制器。（第 4 部分，共 4 部分）。

实例变量 第 23 行创建 PersonQueries 对象。我们使用与第 13.5 节中填充 ListView 相同的技术，因此第 26–27 行创建一个名为 contactList 的 ObservableList<Person>，用于存储 PersonQueries 对象返回的 Person 对象。

方法 initialize 当 FXMLLoader 初始化控制器时，方法 initialize（第 30–40 行）执行以下任务：

- 第 31 行将 contactList 绑定到 ListView，因此每当此 ObservableList<Person> 发生更改时，ListView 都会更新其项目列表。
- 第 32 行调用方法 getAllEntries（在第 43–46 行声明），从数据库获取所有条目并将其放入 contactList。
- 第 35–39 行注册一个 ChangeListener，当用户在 ListView 中选择新项目时显示所选联系人。在此示例中，我们使用 lambda 表达式创建事件处理程序（图 13.15 显示了定义为匿名内部类的类似 ChangeListener）。

### 方法 getAllEntries 和 selectFirstEntry

当应用程序首次执行、当用户单击 **浏览所有** 按钮以及当用户向数据库添加新条目时，方法 getAllEntries（第 43–46 行）调用 PersonQueries 方法 getAllPeople（第 44 行）以获取所有条目。生成的 List<Person> 传递给 ObservableList 方法 setAll，以替换 contactList 的内容。此时，ListView 根据 contactList 的新内容更新其项目列表。

接下来，第 45 行通过调用方法 selectFirstEntry（第 49–51 行）选择 ListView 中的第一个项目。第 50 行选择 ListView 的第一个项目以显示该联系人的数据。

### 方法 displayContact

当在 ListView 中选择一个项目时，方法 initialize 中注册的 ChangeListener 调用 displayContact（第 54–67 行）以显示所选 Person 的数据。如果参数为 null，该方法会清除 TextField 的内容。

### 方法 addEntryButtonPressed

要向数据库添加新条目，可以在显示联系人信息的 TextField 中输入名、姓、电子邮件和电话号码（AddressID 将自动递增），然后单击 **添加条目** 按钮。方法 addEntryButtonPressed（第 70–86 行）调用 PersonQueries 方法 addPerson（第 72–74 行）将新条目添加到数据库。第 85 行调用 getAllEntries 以获取更新后的数据库内容并在 ListView 中显示它们。

### 方法 findButtonPressed

当用户按下 **查找** 按钮时，将调用方法 findButtonPressed（第 89–102 行）。第 91–92 行调用 PersonQueries 方法 getPeopleByLastName 来搜索数据库。请注意，第 92 行将 % 追加到用户输入的文本中。这使得包含 LIKE 运算符的相应 SQL 查询能够定位以用户在 findByLastNameTextField 中输入的字符开头的姓氏。如果存在多个此类条目，当 contactList 更新时（第 95 行）它们都会显示在 ListView 中，并且会选择第一个条目（第 96 行）。

### 方法 browseAllButtonPressed

当用户按下 **浏览所有** 按钮时，方法 browseAllButtonPressed（第 105–108 行）仅调用方法 getAllEntries 以获取所有数据库条目并在 ListView 中显示它们。

## 24.10 存储过程

许多数据库管理系统可以在数据库中存储单个或一组 SQL 语句，以便访问该数据库的程序可以调用它们。此类命名的 SQL 语句集合称为存储过程。JDBC 使程序能够使用实现接口 `CallableStatement` 的对象来调用存储过程。`CallableStatement` 可以接收使用从接口 `PreparedStatement` 继承的方法指定的参数。此外，`CallableStatement` 可以指定输出参数，存储过程可以在其中放置返回值。接口 `CallableStatement` 包含用于指定存储过程中的哪些参数是输出参数的方法。该接口还包含用于获取从存储过程返回的输出参数值的方法。

**可移植性提示 24.5**
虽然创建存储过程的语法在不同的数据库管理系统中有所不同，但接口 `CallableStatement` 为指定存储过程的输入和输出参数以及调用存储过程提供了统一的接口。

**可移植性提示 24.6**
根据接口 `CallableStatement` 的 Java API 文档，为了在数据库系统之间获得最大可移植性，程序应在获取任何输出参数的值之前，处理从 `CallableStatement` 返回的更新计数（指示更新了多少行）或 `ResultSet`。

## 24.11 事务处理

许多数据库应用程序需要保证，在应用程序继续处理下一个数据库操作之前，一系列数据库插入、更新和删除操作能够正确执行。例如，当您在银行账户之间电子转账时，多个因素决定事务是否成功。您首先指定源账户以及希望从该账户转账到目标账户的金额。接下来，您指定目标账户。银行检查源账户以确定其资金是否足以完成转账。如果是，银行会提取指定金额，如果一切顺利，将其存入目标账户以完成转账。如果银行从源账户提取资金后转账失败，会发生什么？在正常的银行系统中，银行会将资金重新存入源账户。如果资金从您的源账户中扣除，而银行没有将资金存入目标账户，您会有什么感受？

事务处理使与数据库交互的程序能够将数据库操作（或一组操作）_将数据库操作（或一组操作）视为单个操作_。此类操作也称为 _原子操作_ 或 _事务_。在事务结束时，可以决定提交事务或回滚事务。提交事务会最终确定数据库操作；作为事务一部分执行的所有插入、更新和删除操作，除非执行新的数据库操作，否则无法撤销。回滚事务会使数据库保持在数据库操作之前的状态。当事务的一部分未能正确完成时，这很有用。在我们

