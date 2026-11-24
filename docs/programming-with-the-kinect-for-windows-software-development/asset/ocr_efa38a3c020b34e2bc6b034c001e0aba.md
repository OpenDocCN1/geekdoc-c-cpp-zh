# # Using the Kinect for Windows SDK

For your first application, you will simply set up the initialization and cleaning functionality. Kinect for Windows SDK gracefully offers you a way to detect current connected devices and will raise an event when anything related to sensors changes on the system.

Following is the code you must implement in the main window (the Kinects_StatusChanged and Initialize methods are explained following the code):

```
using System;
using System.Windows;
using System.Windows.Controls;
using Microsoft.Kinect;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    KinectSensor kinectSensor;
    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        try
        {
            //listen to any status change for Kinects
            KinectSensor.KinectSensors.StatusChanged += Kinects_StatusChanged;

            //loop through all the Kinects attached to this PC, and start the first that is
            connected without an error.
            foreach (KinectSensor kinect in KinectSensor.KinectSensors)
            {
                if (kinect.Status == KinectStatus.Connected)
                {
                    kinectSensor = kinect;
                    break;
                }
            }

            if (KinectSensor.KinectSensors.Count == 0)
                MessageBox.Show("No Kinect found");
            else
                Initialize(); // Initialization of the current sensor
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
        }
    }
}
```