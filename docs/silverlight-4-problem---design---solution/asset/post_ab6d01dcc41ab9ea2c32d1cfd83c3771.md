
there are multiple entries for the same date but different times. Next you add the LINQ equivalent of the GROUP BY statement:

```csharp
group c by c.Measurement.measurement_name into latestMeasurements
```

This creates a collection behind the scenes of key value pairs where the key is the measurement_name field and the value is, of course, the actual value that was recorded. It is important to know that a key value pair collection is being created because you only want one measurement log entry per standard measurement so you still can't use the result just yet. The next part of the query will create a list of key value pairs but ensure that only one measurement value is added to the list for each of the standard measurements:

```csharp
select new
{
    Measurement = latestMeasurements.Key,
    LatestEntry = latestMeasurements.Take(1).SingleOrDefault()
}).ToList();
```

> This type of LINQ query can be confusing and I'll be the first to tell you that I am not an expert in creating complex LINQ queries. Any further help on this topic is pretty much out of scope for this book; however, if you refer to Professional LINQ (Wrox Press, ISBN: 978-0-470-04181-9) by Scott Klein, I'm sure you will come away with a much better understanding of how the previous query actually works and what goes on behind the scenes.

## User Interface Code Behind

The code behind for the MeasurementSummary control is pretty straightforward. As you might have guessed, this control also implements the IDailySummary interface and, as you can see, in Listing 8-5, the LoadSummary method simply retrieves the DailyMeasurementSummary object and sets the DataContext property of the summary control. Once complete, the only thing left is to set the Source property of the most recent user image and for that you just use the exact same technique that was used for the measurement journal. This includes making use of the image_unavailable.png file if the user has not yet uploaded any image files.

### LISTING 8-5: MeasurementSummary.xaml.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Media.Imaging;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class MeasurementSummary : UserControl, IDailySummary
    {
        private MeasurementContext context = new MeasurementContext();

        public MeasurementSummary()
        {
            InitializeComponent();
        }

        #region IDailySummary Members

        public void LoadSummary(int user_id, DateTime summary_date)
        {
            context.Load<DailyMeasurementSummary>(context.
                GetDailyMeasurementSummaryQuery(user_id, summary_date),
                (SummaryLoaded) =>
                {
                    if (!SummaryLoaded.HasError)
                    {
                        IEnumerator<DailyMeasurementSummary> enumerator =
                        SummaryLoaded.Entities.GetEnumerator();
                        {
                            this.DataContext = enumerator.Current;

                            if (enumerator.Current.latest_image != null)
                            {
                                BitmapImage updatedImage = null;

#if DEBUG
                                updatedImage = new BitmapImage(new
                                    Uri(String.Format("http://localhost:1154/UploadedImages/{0}",
                                    enumerator.Current.latest_image), UriKind.Absolute));
#else
                                updatedImage = new BitmapImage(new
                                    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
                                    SummaryLoaded.Value.latest_image), UriKind.Absolute));
#endif

                                updatedImage.CreateOptions =
                                    BitmapCreateOptions.IgnoreImageCache;
                                CurrentImage.Source = updatedImage;
                            }
                            else
                            {
                                CurrentImage.Source = new BitmapImage(new
                                    Uri("/Images/image_unavailable.png", UriKind.Relative));
                            }
                        }
                    }
                }, null);
        }
    #endregion

    }
}
```

Now that the code behind is complete, you should be able to run the project and enter some of your current measurements into the measurement log page. Once you finish, you can come back to the dashboard and you should be presented with a MeasurementSummary control similar to the one shown in Figure 8-5.

## Adding Printing Support

Now that all the summary controls are complete and the dashboard is pretty much finished, it’s time to turn your attention to adding printing support for the various DataGrid controls on the food, exercise, and measurement log pages. It seems like a reasonable assumption that some users might be interested in printing a hard copy of their entries. Now, of course, those users always have the option of using the basic browser printing functionality. However, printing functionality does not always work out well for a Silverlight application. At best, it leaves the user with a full-blown screenshot of the application including the banner, navigation menu, data input controls and other elements, none of which are interesting to the user making the hard copy.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_366_0.png)

FIGURE 8-5

As you probably know, one glaring omission from previous versions of Silverlight was interacting with the printer directly from code. Because of this limitation, it became difficult to nearly impossible for users to print reports or other areas of the screen of interest. Luckily, Microsoft heard users’ requests and added a great new feature to Silverlight 4 — Printer support.

To use this feature, you first need to add a new item to the right-click context menu on the food log page. The following code shows the updated XAML code for the context menu:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_366_1.png)

```xml
<Canvas x:Name="RightClickMenu" Style="{StaticResource RightClickMenuStyle}" >
    <Border x:Name="RightClickBorder" Style="{StaticResource RightClickMenuBorderStyle}" >
        <StackPanel>
            <TextBlock x:Name="DeleteEntryMenu"
                Text="Delete Selected Entries" Style="{StaticResource
                RightClickMenuItemStyle}" />
            <TextBlock x:Name="PrintMenuItem" Text="Print Entries"
                Style="{StaticResource RightClickMenuItemStyle}" />
            <TextBlock x:Name="CancelMenuItem" Text="Cancel"
                Style="{StaticResource RightClickMenuItemStyle}" />
        </StackPanel>
    </Border>
</Canvas>
```

In the code behind, you also need to add a MouseLeftButtonDown event handler, which is responsible for the actual printing of the DataGrid control.

`PrintEntryMenu.MouseLeftButtonDown += new MouseButtonEventHandler(PrintEntryMenu_MouseLeftButtonDown);`

Code snippet FoodLog.xaml.cs

In the following code, in order to print the contents of the FoodLogGrid, you first must create a new PrintDocument object. Next, you assign a name for the document, which in this case is just Food Log Entries. Most of the action takes place in the PrintPage event handler, which simply uses the PrintableArea object to stretch the FoodLogGrid to take up all available space. Then the PageVisual object is set to the actual FoodLogGrid. Finally, the Print method is called and this brings up the printer dialog and begins the printing operation.

```csharp
protected void PrintEntryMenu_MouseLeftButtonDown(object sender,
    MouseButtonEventArgs e)
{
    PrintDocument entries = new PrintDocument();
    entries.DocumentName = "Food Log Entries";
    entries.PrintPage += (se, ev) =>
    {
        FoodLogGrid.Width = ev.PrintableArea.Width;
        FoodLogGrid.Height = ev.PrintableArea.Height;
        ev.PageVisual = FoodLogGrid;
        ev.HasMorePages = false;
    };
    entries.Print();
    RightClickMenu.Visibility = Visibility.Collapsed;
}
```

Code snippet FoodLog.xaml.cs

Basically, the PrintPage event handler is hit just before the page actually prints. This is where you actually need to tell Silverlight what you're printing. Stretching the content is an optional step, so the most important thing to do is make sure the PageVisual object is set to the content you want printed. As mentioned earlier, this can be any object derived from UIElement.

In this particular example, you are only concerned about printing the FoodLogGrid, so there's only one formatted page to be concerned about. This is why the HasMorePages variable is set to false. If you needed to print a large amount of content and wanted to control exactly what appeared on each page, you could set HasMorePages to true and the PrintPage event handler code would hit again, so that you could format the next available page and set the PageVisual.

Again, this is a pretty simple interface and lacks some advanced formatting control — but it is a start. Don't be surprised if upcoming versions of Silverlight tweak the way this all works, adding more formatting options and controlling the printing process, in general.
