# # Application Data

For the data that is used from the UI, the application defines a few types in the subdirectory DataModel.

The class MenuCard (code file MenuCard/DataModel/MenuCard.cs) represents a menu card that contains the major data of the application. This class defines the properties Title, Description, and Image to be used for display. Like all the classes used for data binding, it derives from the base class BindableBase. BindingBase offers an implementation of INotifyPropertyChanged. The method SetProperty that is invoked with the set accessors of the properties is implemented by this base class for change notification. This base class does not yet exist but will be created in the next section with a Visual Studio item template:

```
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Media.Imaging;
using Windows.UI.Xaml.Navigation;

namespace Wrox.Win8.DataModel
{
    public class MenuCard : BindableBase
    {
        private string title;
        public string Title
        {
            get { return title; }
            set
            {
                SetProperty(ref title, value);
                SetDirty();
            }
        }

        private string description;
        public string Description
        {
            get { return description; }
            set
            {
                SetProperty(ref description, value);
                SetDirty();
            }
        }

        private ImageSource image;
        public ImageSource Image
        {
            get { return image; }
            set { SetProperty(ref image, value); }
        }

        private string imagePath;
        public string ImagePath
        {
            get { return imagePath; }
            set { imagePath = value; }
        }
    }
}
```