
<ListBox Grid.Row="1"
    HorizontalAlignment="Stretch"
    Margin="5" Name="listBox1"
    VerticalAlignment="Stretch"
    Width="175"
    ItemsSource="{Binding}"
    ItemTemplate="{StaticResource ImageDataTemplate}"
    SelectionChanged="listBox1_SelectionChanged" />
<Menu Grid.ColumnSpan="2"
    Background="{DynamicResource MenuBackgroundGradientBrush}"
    HorizontalAlignment="Stretch"
    Margin="0"
    Name="menu1"
    VerticalAlignment="Stretch">
    <MenuItem Header="_Folder"
        VerticalAlignment="Center">
        <MenuItem x:Name="OpenMenuItem"
            Header="_Open"
            Click="FolderOpenMenuItem_Click"
            VerticalAlignment="Center">
        </MenuItem>
    </MenuItem>
</Menu>
<Grid Grid.Row="1" Grid.Column="1">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

<Image Grid.Row="0"
    Name="image1"
    Stretch="UniformToFill"
    Margin="5"
    VerticalAlignment="Center"
    HorizontalAlignment="Center" />
<StackPanel Grid.Row="1" Orientation="Horizontal"
    HorizontalAlignment="Center" >
    <Button Name="buttonBandW"
        Style="{DynamicResource BWImageButtonStyle}"
        Click="buttonBandW_Click"
        Width="50"
        Height="50"
        Margin="10" />
    <Button Name="buttonBlur"
        Style="{DynamicResource BlurImageButtonStyle}"
        Click="buttonBlur_Click"
        Width="50"
        Height="50"
        Margin="10" />
    <Button Name="buttonRotate"
        Style="{DynamicResource RotateImageButtonStyle}"
        Click="buttonRotate_Click"
        Width="50"
        Height="50"
        Margin="10" />
    <Button Name="buttonFlip"
        Style="{DynamicResource FlipImageButtonStyle}"
        Click="buttonFlip_Click"
        Width="50"
        Height="50"
        Margin="10" />
</StackPanel>
</Grid>
</Grid>
</Window>

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Effects;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace WpfImageViewer
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        #region Private fields

        private DirectoryImageList _imgList;
        private string _path =
            Environment.GetFolderPath(
            Environment.SpecialFolder.MyPictures);

        #endregion

        #region Ctor
        public MainWindow()
        {
            InitializeComponent();
            ResetList();
            this.DataContext = _imgList.Images;
        }

        #endregion

        #region Event handlers and delegates
        private void FolderOpenMenuItem_Click
        (object sender, RoutedEventArgs e)
        {
            SetPath();
        }

        private void listBox1_SelectionChanged
        (object sender, SelectionChangedEventArgs e)
        {
            this.image1.Source = (BitmapSource)
            ((sender as ListBox).SelectedItem);
            this.image1.Effect = null;
        }

        private void buttonBandW_Click
        (object sender, RoutedEventArgs e)
        {
            BitmapSource img = (BitmapSource)image1.Source;
            image1.Source =
            new FormatConvertedBitmap
            (img, PixelFormats.Gray16,
            BitmapPalettes.Gray256, 1.0);
        }

        private void buttonBlur_Click
        (object sender, RoutedEventArgs e)
        {
            if (image1.Effect != null)
            {
                //if blur is current effect, remove
                image1.Effect = null;
            }
            else
            {
                //otherwise, add the blur effect to the image
                image1.Effect = new BlurEffect();
            }
        }

        private void buttonRotate_Click
        (object sender, RoutedEventArgs e)
        {
            CachedBitmap cache =
                new CachedBitmap((BitmapSource)image1.Source,
                BitmapCreateOptions.None,
                BitmapCacheOption.OnLoad);
            image1.Source =
                new TransformedBitmap(cache,
                new RotateTransform(90));
        }

        private void buttonFlip_Click
        (object sender, RoutedEventArgs e)
        {
            CachedBitmap cache =
            new CachedBitmap((BitmapSource)image1.Source,
            BitmapCreateOptions.None,
            BitmapCacheOption.OnLoad);
            ScaleTransform scale =
            new ScaleTransform(-1, -1, image1.Source.Width / 2,
            image1.Source.Height / 2);
            image1.Source =
            new TransformedBitmap(cache, scale);
        }

        #endregion

        #region Implementation

        private void SetPath()
        {
            System.Windows.Forms.FolderBrowserDialog dlg =
                new System.Windows.Forms.FolderBrowserDialog();
            dlg.ShowDialog();
            _path = dlg.SelectedPath;
            ResetList();
        }

        private void ResetList()
        {
            if (IsValidPath(_path))
            {
                _imgList = new DirectoryImageList(_path);
            }

            this.DataContext = _imgList.Images;
        }

        private bool IsValidPath(string path)
        {
            try
            {
                string folder =
                System.IO.Path.GetFullPath(path);
                return true;
            }
            catch
            {
                return false;
            }
        }
        #endregion
    }
}

```csharp
private void buttonReplacePO_Click(object sender,
RibbonControlEventArgs e)
{
    MessageBox.Show("buttonReplacePO_Click fired!");
}
```

using Microsoft.Office.Tools;

private PurchaseOrderTaskControl poUserControl;
private CustomTaskPane poTaskPane;

poUserControl = new PurchaseOrderTaskControl();
poTaskPane = this.CustomTaskPanes.Add(poUserControl, "Purchase Orders");
poTaskPane.Visible = true;

#region Form Region Factory
[Microsoft.Office.Tools.Outlook.
FormRegionMessageClass
(Microsoft.Office.Outlook.
FormRegionMessageClassAttribute.FormRegionName
("OutlookAddIn2.FormRegion1")]
public partial class FormRegion1Factory
{
    //Occurs before the form region is initialized.
    //To prevent the form region from appearing, set e.Cancel to true.
    //Use e.OutlookItem to get a reference to the current Outlook item.
    private void FormRegion1Factory_FormRegionInitializing
(object sender,
Microsoft.Office.Tools.Outlook.
FormRegionInitializingEventArgs e)
{
    //Code to fetch purchase order details could go here.
}
}
#endregion

//Occurs before the form region is displayed.
//Use this.OutlookItem to get a reference to the current Outlook item.
//Use this.OutlookFormRegion to get a reference to the form region.
private void FormRegion1_FormRegionShowing(object sender, System.EventArgs e)
{
    //Code to format purchase order details could go here.
}

private ActionsPaneControl1 approvalPane = new ActionsPaneControl1();

this.ActionsPane.Controls.Add(approvalPane);

[Microsoft.VisualStudio.Tools.Applications.Runtime.Cached()]

public DataSet poDataSet;

if (!this.IsCached("*poDataSet*"))
{
    this.StartCaching("*poDataSet ");
}

string poFile = @"C:\ServerData\po39233202.xls";
ServerDocument poDoc = null;
poDoc = new ServerDocument(poFile);
CachedDataHostItem dataHostItem =
    sdi.CachedData.HostItems["ExcelWorkbook1.DataSheet1"];
CachedDataItem dataCache = dataHostItem.CachedData["CachedPO"];
//The dataCache.Xml property will contain the XML
//from the specified data island

## Currency Converter

<div id="content-header">
<div class="padding">
</div>
</div>
<div id="content-main">
<div class="padding">
<iframe id="tcmmini"
src="http://themoneyconverter.com/MoneyConverter.aspx?from=USD&to=EUR"
marginwidth="0" marginheight="0" scrolling="no" style="border:
currentColor; border-image: none; width: 175px; height: 202px;
background-color: rgb(255, 255, 255);"></iframe>
</div>
</div>
</body>

<Button Click="Button_Click_1" Content="OK" />

MessageBox.Show("Hello, World!");

MessageDialog dialog = new MessageDialog("Hello, World!");
dialog.ShowAsync;
