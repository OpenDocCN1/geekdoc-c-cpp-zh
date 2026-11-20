

```java
import javafx.beans.value.ObservableValue;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.fxml.FXML;
import javafx.scene.control.ListView;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;

public class CoverViewerController {
   // instance variables for interacting with GUI
   @FXML private ListView<Book> booksListView;
   @FXML private ImageView coverImageView;

   // stores the list of Book objects
   private final ObservableList<Book> books =
      FXCollections.observableArrayList();

   // initialize controller
   public void initialize() {
      // populate the ObservableList<Book>
      books.add(new Book("Android How to Program",
         "images/small/androidhtp.jpg", "images/large/androidhtp.jpg"));
      books.add(new Book("C How to Program",
         "images/small/chtp.jpg", "images/large/chtp.jpg"));
      books.add(new Book("C++ How to Program",
         "images/small/cpphtp.jpg", "images/large/cpphtp.jpg"));
      books.add(new Book("Visual C# How to Program",
         "images/small/vcshtp.jpg", "images/large/vcshtp.jpg"));
      books.add(new Book("Java How to Program",
         "images/small/jhtp.jpg", "images/large/jhtp.jpg"));
      books.add(new Book("Visual Basic How to Program",
         "images/small/vbhtp.jpg", "images/large/vbhtp.jpg"));
      books.add(new Book("Internet and World Wide Web How to Program",
         "images/small/iw3htp.jpg", "images/large/iw3htp.jpg"));
      booksListView.setItems(books); // bind ListView to books

   // when ListView selection changes, show large cover in ImageView
   booksListView.getSelectionModel().selectedItemProperty().
      addListener(
      new ChangeListener<Book>() {
         @Override
         public void changed(ObservableValue<? extends Book> ov,
            Book oldValue, Book newValue) {
            coverImageView.setImage(
               new Image(newValue.getLargeImage()));
         }
      });
   }
}
```

### @FXML 实例变量

第 14–15 行声明了控制器的 @FXML 实例变量。请注意，ListView 是一个泛型类。在此示例中，ListView 显示 Book 对象。Book 类包含三个 String 实例变量及其对应的 set 和 get 方法：

- title—书的标题。
- thumbImage—书的缩略图路径（在下一个示例中使用）。
- largeImage—书的大封面图片路径。

该类还提供一个 toString 方法，用于返回书的标题，以及一个用于初始化这三个实例变量的构造函数。您应将本章示例文件夹中的 Book 类复制到包含 CoverViewer.fxml、CoverViewer.java 和 CoverViewerController.java 的文件夹中。

### 实例变量 books

第 18–19 行将 books 实例变量定义为 ObservableList<Book>，并通过调用 FXCollections 的静态方法 observableArrayList 进行初始化。该方法返回一个空集合对象（类似于 ArrayList），该对象实现了 ObservableList 接口。

### 初始化 books ObservableList

initialize 方法中的第 24–37 行向 books 集合中创建并添加 Book 对象。第 38 行将此集合传递给 ListView 的 setItems 方法，该方法将 ListView 与 ObservableList 绑定。这种数据绑定使 ListView 能够自动显示 Book 对象。默认情况下，ListView 显示每个 Book 的字符串表示形式。（在下一个示例中，您将自定义此行为。）

### 监听 ListView 选择变化

为了将正在显示的书籍封面与当前选中的书籍同步，我们监听 ListView 所选项目的变化。默认情况下，ListView 支持单选——一次只能选择一个项目。ListView 也支持多选。选择类型由 ListView 的 MultipleSelectionModel（javax.scene.control 包中 SelectionModel 的子类）管理，它包含可观察属性以及用于操作相应 ListView 项目的各种方法。

要响应选择变化，您需要为 MultipleSelectionModel 的 selectedItem 属性注册监听器（第 41–51 行）。ListView 的 getSelectionModel 方法返回一个 MultipleSelectionModel 对象。在此示例中，MultipleSelectionModel 的 selectedItemProperty 方法返回一个 ReadOnlyObjectProperty<Book>，相应的 ChangeListener 接收其 oldValue 和 newValue 参数——分别是先前选中的和新选中的 Book 对象。

第 47–48 行使用 newValue 的大图片路径初始化一个新的 Image（javax.scene.image 包）——这会从该路径加载图片。然后我们将新的 Image 传递给 coverImageView 的 setImage 方法以显示图片。

## 13.6 覆盖查看器应用：自定义 ListView 单元格

在前一个示例中，ListView 显示了 Book 的字符串表示形式（即其标题）。在此示例中，您将创建一个自定义 ListView 单元格工厂，以创建使用 VBox、ImageView 和 Label 显示每本书的缩略图和标题的单元格（图 13.16）。

![](img/4280821619cd5e3c795c4b5e26f298e0_600_0.png)

图 13.16 | 选中“Java 程序设计”的覆盖查看器应用。

### 13.6.1 技术概览

### 用于自定义 ListView 单元格格式的 ListCell 泛型类

如您在第 13.5 节中所见，ListView 单元格默认显示 ListView 项目的字符串表示形式。要创建自定义单元格格式，您必须首先定义 ListCell 泛型类（javax.scene.control 包）的子类，以指定如何创建 ListView 单元格。当 ListView 显示项目时，它会从其单元格工厂获取 ListCell。您将使用 ListView 的 setCellFactory 方法将默认单元格工厂替换为返回 ListCell 子类对象的工厂。您将覆盖此类的 updateItem 方法，以指定单元格的自定义布局和内容。

### 以编程方式创建布局和控件

迄今为止，您一直使用 JavaFX Scene Builder 以可视化方式创建 GUI。在此应用中，您还将以编程方式创建部分 GUI——事实上，我们在 Scene Builder 中向您展示的所有内容也都可以直接在 Java 代码中完成。特别是，您将创建并配置一个包含 ImageView 和 Label 的 VBox 布局。VBox 表示自定义 ListView 单元格格式。

### 13.6.2 复制 CoverViewer 应用

此应用的 FXML 布局以及 Book 和 CoverViewer 类与第 13.5 节中的相同，CoverViewerController 类只有一条新语句。在此示例中，我们将展示一个实现自定义 ListView 单元格工厂的新类以及 CoverViewerController 类中的那条新语句。与其从头创建一个新应用，不如将前一个示例中的 CoverViewer 应用复制到名为 CoverViewerCustomListView 的新文件夹中。

### 13.6.3 ImageTextCell1 自定义单元格工厂类

ImageTextCell1 类（图 13.17）定义了此版本覆盖查看器应用的自定义 ListView 单元格布局。该类扩展 ListCell<Book>，因为它定义了 ListView 单元格中 Book 的自定义呈现。

```java
// Fig. 13.16: ImageTextCell1.java
// Custom ListView cell factory that displays an Image and text
import javafx.geometry.Pos;
import javafx.scene.control.Label;
import javafx.scene.control.ListCell;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
import javafx.scene.layout.VBox;
import javafx.scene.text.TextAlignment;

public class ImageTextCell1 extends ListCell<Book> {
    private VBox vbox = new VBox(8.0); // 8 points of gap between controls
    private ImageView thumbnailView = new ImageView(); // initially empty
    private Label label = new Label();

    // constructor configures VBox, ImageView and Label
    public ImageTextCell1() {
        vbox.setAlignment(Pos.CENTER); // center VBox contents horizontally

        thumbnailView.setPreserveRatio(true);
        thumbnailView.setFitHeight(100.0); // thumbnail 100 points tall
        vbox.getChildren().add(thumbnailView); // attach to VBox

        label.setWrapText(true); // wrap if text too wide to fit in label
        label.setTextAlignment(TextAlignment.CENTER); // center text
        vbox.getChildren().add(label); // attach to VBox

        setPrefWidth(USE_PREF_SIZE); // use preferred size for cell width
    }

    // called to configure each custom ListView cell
    @Override
    protected void updateItem(Book item, boolean empty) {
        // required to ensure that cell displays properly
        super.updateItem(item, empty);

        if (empty || item == null) {
            setGraphic(null); // don't display anything
        }
        else {
            // set ImageView's thumbnail image
            thumbnailView.setImage(new Image(item.getThumbImage()));
            label.setText(item.getTitle()); // configure Label's text
        }
    }
}
```

图 13.17 | 显示图像和文本的自定义 ListView 单元格工厂。

