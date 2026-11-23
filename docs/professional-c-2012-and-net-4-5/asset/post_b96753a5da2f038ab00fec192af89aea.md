
- RichTextBox — A simple viewer that also allows editing (as long as the IsReadOnly property is not set to true). The RichTextBox doesn’t display the document with multiple columns but instead in scroll mode. This is similar to the Web layout in Microsoft Word. The scrollbar can be enabled by setting the HorizontalScrollBarVisibility to ScrollBarVisibility.Auto.

- FlowDocumentScrollViewer — A reader that is meant to be read but not edit documents. This reader enables zooming into the document. There’s also a toolbar with a slider for zooming that can be enabled with the property IsToolBarEnabled. Settings such as CanIncreaseZoom, CanDecreaseZoom, MinZoom, and MaxZoom enable setting the zoom features.

- FlowDocumentPageViewer — A viewer that paginates the document. With this viewer you not only have a toolbar to zoom into the document, you can also switch from page to page.

- FlowDocumentReader — A viewer that combines the functionality of FlowDocumentScrollViewer and FlowDocumentPageViewer. This viewer supports different viewing modes that can be set from the toolbar or with the property ViewingMode that is of type FlowDocumentReaderViewingMode. This enumeration has the possible values Page, TwoPage, and Scroll. The viewing modes can also be disabled according to your needs.

The sample application to demonstrate flow documents defines several readers such that one reader can be chosen dynamically. Within the Grid element you can find the FlowDocumentReader, RichTextBox, FlowDocumentScrollViewer, and FlowDocumentPageViewer. With all the readers the Visibility property is set to Collapsed, so on startup none of the readers appear. The ComboBox that is the first child element within the grid enables the user to select the active reader. The ItemsSource property of the ComboBox is bound to the Readers property to display the list of readers. On selection of a reader, the method OnReaderSelectionChanged is invoked (XAML file FlowDocumentsDemo/MainWindow.xaml):

```
<Grid x:Name="grid">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<ComboBox ItemsSource="{Binding Readers}" Grid.Row="0" Grid.Column="0"
Margin="4" SelectionChanged="OnReaderSelectionChanged"
SelectedIndex="0">
<ComboBox.ItemTemplate>
<DataTemplate>
<StackPanel>
<TextBlock Text="{Binding Name}" />
</StackPanel>
</DataTemplate>
</ComboBox.ItemTemplate>
</ComboBox>
<Button Grid.Column="1" Margin="4" Padding="3" Click="OnOpenDocument">
Open Document...
</Button>
<FlowDocumentReader ViewingMode="TwoPage" Grid.Row="1"
Visibility="Collapsed" Grid.ColumnSpan="2" />
<RichTextBox IsDocumentEnabled="True" HorizontalScrollBarVisibility="Auto"
VerticalScrollBarVisibility="Auto" Visibility="Collapsed"
Grid.Row="1" Grid.ColumnSpan="2" />
<FlowDocumentScrollViewer Visibility="Collapsed" Grid.Row="1"
Grid.ColumnSpan="2" />
<FlowDocumentPageViewer Visibility="Collapsed" Grid.Row="1"
Grid.ColumnSpan="2" />
</Grid>
```

The Readers property of the MainWindow class invokes the GetReaders method to return to return the readers to the ComboBox data binding. The GetReaders method returns the list assigned to the variable documentReaders. In case documentReaders was not yet assigned, the LogicalTreeHelper class is used to get all the flow document readers within the grid. As there is not a base class for a flow document reader nor an interface implemented by all readers, the LogicalTreeHelper looks for all elements of type FrameworkElement that have a property Document. The document property is common to all flow document readers. With every reader a new anonymous object is created with the properties Name and Instance. The Name property is used to appear in the ComboBox to enable the user to select the active reader, and the Instance property holds a reference to the reader to show the reader if it should be active (code file FlowDocumentsDemo/MainWindow.xaml.cs):

```
public IEnumerable<object> Readers
{
    get
    {
        return GetReaders();
    }
}

private List<object> documentReaders = null;
private IEnumerable<object> GetReaders()
{
    return documentReaders ?? (documentReaders =
        LogicalTreeHelper.GetChildren(grid).OfType<FrameworkElement>()
        .Where(el => el.GetType().GetProperties()
        .Select(el => new
        {
            Name = el.PropertyType.Name == "Document" ? Count() > 0
        .Select(el => new
        {
            Name = el.GetType().Name,
            Instance = el
        }).Cast<object>().ToList();)
    }
```

When the user selects a flow document reader, the method OnReaderSelectionChanged is invoked. The XAML code that references this method was shown earlier. Within this method the previously selected flow document reader is made invisible by setting it to collapsed, and the variable activeDocumentReader is set to the selected reader:

```
private void OnReaderSelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    dynamic item = (sender as ComboBox).SelectedItem;

    if (activeDocumentReader != null)
    {
        activeDocumentReader.Visibility = Visibility.Collapsed;
    }
    activeDocumentReader = item.Instance;
}
```

```
private dynamic activeDocumentReader = null;
```

> NOTE The sample code makes use of the dynamic keyword—the variable activeDocumentReader is declared as dynamic type. The dynamic keyword is used because the SelectedItem from the ComboBox either returns a FlowDocumentReader, a FlowDocumentScrollViewer, a FlowDocumentPageViewer, or a RichTextBox. All these types are flow document readers that offer a Document property of type FlowDocument. However, there’s no common base class or interface defining this property. The dynamic keyword allows accessing these different types from the same variable and using the Document property. The dynamic keyword is explained in detail in Chapter 12, “Dynamic Language Extensions.”

When the user clicks the button to open a document, the method OnOpenDocument is invoked. With this method the XmlReader class is used to load the selected XAML file. If the reader returns a FlowDocument (which is the case when the root element of the XAML is the FlowDocument element, the Document property of the activeDocumentReader is assigned, and the Visibility is set to visible:

```
private void OnOpenDocument(object sender, RoutedEventArgs e)
{
    try
    {
        var dlg = new OpenFileDialog();
        dlg.DefaultExt = "*.xaml";
        dlg.InitialDirectory = Environment.CurrentDirectory;
        if (dlg.ShowDialog() == true)
        {
            using (FileStream xamlFile = File.OpenRead(dlg.FileName))
            {
                var doc = XamlReader.Load(xamlFile) as FlowDocument;
                if (doc != null)
                {
                    activeDocumentReader.Document = doc;
                    activeDocumentReader.Visibility = Visibility.Visible;
                }
            }
        }
    }
    catch (XamlParseException ex)
    {
        MessageBox.Show(string.Format("Check content for a flow document. {0}",
            ex.Message));
    }
}
```

The running application is shown in Figure 37-11. This figure shows a flow document with the FlowDocumentReader in TwoPage mode.

![](img/9fdff676649c44eb6299d9627f96c2c3_1226_0.png)

FIGURE 37-11

## FIXED DOCUMENTS

Fixed documents always define the same look, the same pagination, and use the same fonts—no matter where the document is copied or used. WPF defines the class FixedDocument to create fixed documents, and the class DocumentViewer to view fixed documents.

This section uses a sample application to create a fixed document programmatically by requesting user input for a menu plan. The data for the menu plan is the content of the fixed document. Figure 37-12 shows the main user interface of this application, where the user can select a day with the DatePicker class, enter menus for a week in a DataGrid, and click the Create Doc button to create a new FixedDocument. This application uses Page objects that are navigated within a NavigationWindow. Clicking the Create Doc button navigates to a new page that contains the fixed document.

![](img/9fdff676649c44eb6299d9627f96c2c3_1227_0.png)

FIGURE 37-12

The event handler for the Create Doc button, OnCreateDoc, navigates to a new page. To do this, the handler instantiates the new page, DocumentPage. This page includes a handler, NavigationService_LoadCompleted, that is assigned to the LoadCompleted event of the NavigationService. Within this handler the new page can access the content that is passed to the page. Then the navigation is done by invoking the Navigate method to page2. The new page receives the object menu that contains all the menu information needed to build the fixed page. menu is a readonly variable of type ObservableCollection<MenuEntry>. (code file CreateExps/MenuPlanner.xaml.cs):

```
private void OnCreateDoc(object sender, RoutedEventArgs e)
{
    if (menu.Count == 0)
    {
        MessageBox.Show("Select a date first", "Menu Planner",
            MessageBoxButton.OK);
        return;
    }
    var page2 = new DocumentPage();
    NavigationService.LoadCompleted +=
        page2.NavigationService_LoadCompleted;
    NavigationService.Navigate(page2, menu);
}
```
