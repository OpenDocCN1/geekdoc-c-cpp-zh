
understand a few things about dependency properties. First, they are often used to reference resources and styles as dynamic resources, not static resources. Second, they are identified in the documentation of the WPF components. Finally, to help expand your concept of binding, keep in mind that the Style property is in fact a dependency property.

Every control can be associated with one or more styles. As part of your development, you can create a style just as you create a resource. Styles can be assigned similarly to resources — that is, either by referencing them by name when assigning a new style to an instance of a control, or by creating a style that is associated with all instances of a given type. In either case, the Style property of a control is what is known as a dependency property.

When you hear the term dependency you may initially assume this means the property has a dependency on some other item. However, in the context of WPF, a better way to think of the term dependency is that “it depends on who set that specific value in the object that defines that property.” A dependency property isn’t dependent on some external item; the property’s value varies over time depending upon the last update to the property.

Going into the details of why this occurs is beyond the scope of this chapter. However, dependency properties are coupled with change notification logic, and play a significant role in things such as animation and 3-D layout. For our purposes, the goal is to demonstrate the usefulness of dependency properties and how to create a custom dependency property.

To this end, start by assuming that you would like the ImageRotator control to notify its parent container whenever the path for images changes. The traditional way to do this, using a custom event, is illustrated in the code for the ImageRotator control:

```vb
Public Class ImageRotator
    Private m_ImageList As String() = ()
    Private m_curIndex As Integer = 0
    Private m_curImagePath As String = ""
    Private Thumbnail As String

    Public Event ImagePathChanged(ByVal sender As Object, ByVal e As String)

    Private Sub Grid1_Loaded(ByVal sender As System.Object,
        ByVal e As System.Windows.RoutedEventArgs) Handles
        Grid1.Loaded
        m_CurImagePath = Environment.GetFolderPath(Environment.SpecialFolder.MyPictures)
        RaiseEvent ImagePathChanged(Me, m_CurImagePath)
        LoadImages()
    End Sub

    Private Sub ButtonBrowse_Click(ByVal sender As System.Object,
        ByVal e As System.Windows.RoutedEventArgs) Handles
        ButtonBrowse.Click
        Dim folderDialog As System.Windows.Forms.FolderBrowserDialog =
            New System.Windows.Forms.FolderBrowserDialog()
        folderDialog.Description = "Select the folder for images."
        folderDialog.SelectedPath = m_curImagePath
        Dim res As System.Windows.Forms.DialogResult = folderDialog.ShowDialog()
        If res = System.Windows.Forms.DialogResult.OK Then
            RaiseEvent ImagePathChanged(folderDialog.SelectedPath)
            RaiseEvent ImagePathChanged(Me, m_curImagePath)
            LoadImages()
        End If
    End Sub

    Private Sub LoadImages()
        Image1.Source = Nothing
        m_ImageList = System.IO.Directory.GetFiles(m_curImagePath, "*.jpg")
        m_curIndex = 0
        If m_ImageList.Count > 0 Then
            m_ImageSource = New System.Windows.Media.Imaging.BitmapImage(
                New System.Uri(m_ImageList(m_curIndex)))
        End If
    End Sub

    Private Sub ButtonPrev_Click(ByVal sender As System.Object,
        ByVal e As System.Windows.RoutedEventArgs) Handles
        ButtonPrev.Click
        If m_ImageList.Count > 0 Then
            m_curIndex -= 1
            If m_curIndex < 0 Then
                m_curIndex = m_ImageList.Count - 1
            End If
            m_ImageSource = New System.Windows.Media.Imaging.BitmapImage(
                New System.Uri(m_ImageList(m_curIndex)))
        End If
    End Sub

    Private Sub ButtonNext_Click(ByVal sender As System.Object,
        ByVal e As System.Windows.RoutedEventArgs) Handles
        ButtonNext.Click
        If m_ImageList.Count > 0 Then
            m_curIndex += 1
            If m_curIndex > m_ImageList.Count - 1 Then
                m_curIndex = 0
            End If
            m_ImageSource = New System.Windows.Media.Imaging.BitmapImage(
                New System.Uri(m_ImageList(m_curIndex)))
        End If
    End Sub

    Private Sub StackPanelPrev_MouseEnter(ByVal sender As System.Object,
        ByVal e As System.Windows.Input.MouseEventArgs) Handles StackPanelPrev.MouseEnter
        ButtonPrev.Visibility = Windows.Visibility.Visible
    End Sub

    Private Sub StackPanelPrev_MouseLeave(ByVal sender As System.Object,
        ByVal e As System.Windows.Input.MouseEventArgs) Handles StackPanelPrev.MouseLeave
        ButtonPrev.Visibility = Windows.Visibility.Hidden
    End Sub

    Private Sub StackPanelNext_MouseEnter(ByVal sender As System.Object,
        ByVal e As System.Windows.Input.MouseEventArgs) Handles StackPanelNext.MouseEnter
        ButtonNext.Visibility = Windows.Visibility.Visible
    End Sub

    Private Sub StackPanelNext_MouseLeave(ByVal sender As System.Object,
        ByVal e As System.Windows.Input.MouseEventArgs) Handles StackPanelNext.MouseLeave
        ButtonNext.Visibility = Windows.Visibility.Hidden
    End Sub

End Class
```

Code snippet from ImageRotator.vb

The preceding code block is mostly the same code which previously existed in the MainWindow.vb class. The changes to support a custom event have been highlighted in bold. Notice that in addition to the declaration of the custom event and the custom property, which is passed with the event, the only other change is to raise that event as required.

Now that we have a custom event, let's take the updated (and much shorter) code for the main window and add a handler for this event. You'll find the new event handler at the bottom of the following code block:

```vb
Class MainWindow
    'Move Window
    Private Sub Rectangle_MouseLeftButtonDown(ByVal sender As Object,
        ByVal e As System.Windows.Input.MouseButtonEventArgs) _
        Handles TitleBar.MouseLeftButtonDown
        Me.DragMove()
    End Sub
    'Minimize
    Private Sub ButtonMin_Click(ByVal sender As Object,
        ByVal e As RoutedEventArgs) Handles ButtonMin.Click
        Me.WindowState = WindowState.Minimized
    End Sub
    Private Sub ButtonMax_Click(ByVal sender As Object,
        ByVal e As RoutedEventArgs) Handles ButtonMax.Click
        If (Me.WindowState = WindowState.Maximized) Then
            Me.WindowState = WindowState.Normal
        Else
            Me.WindowState = WindowState.Maximized
        End If
    End Sub
    Private Sub ButtonClose_Click(ByVal sender As Object,
        ByVal e As RoutedEventArgs) Handles ButtonClose.Click
        Me.Close()
    End Sub
    'Resize
    Private Sub ThumbResize_DragDelta(ByVal sender As System.Object,
        ByVal e As Primitive.DragDeltaEventArgs) Handles ThumbResize.DragDelta
        If (Me.Height + e.VerticalChange < Me.MinHeight) Then
            Me.Height = Me.MinHeight
        Else
            Me.Height += e.VerticalChange
        End If
        If (Me.Width + e.HorizontalChange < Me.MinWidth) Then
            Me.Width = Me.MinWidth
        Else
            Me.Width += e.HorizontalChange
        End If
    End Sub
    Private Sub ImageRotator_UpdatedPath(ByVal sender As Object,
        ByVal e As String) Handles ImageRotator.ImagePathChanged
        lblImageWindowTitle.Content = e
    End Sub
End Class
```

The new event handler is shown at the bottom of the code handling the new ImagePathChanged event from the ImageRotator control (instance ImageRotator1 is shown within the window). At this point the view in the designer for the updated window is shown in Figure 17-13. There have been a couple of changes related to the display, including the addition of a Label control, as referenced in the event handler.

![](img/855329d412afe94041d9d66af91073f1_695_0.png)

### FIGURE 17-13

In moving the previous Image controls into a user control, other changes were made. First, as previously discussed, the stylish button on the title rectangle was removed and placed in the control. In its place, although not visible, is the Label control. labelWindowTitle. This label is the target of the new event and will display the image folder. Next, note that the buttons on the title rectangle have been updated. These updated graphics were imported from the Visual Studio 10 image library. You'll find the library under the Visual Studio 10 installation folder within the Common7 folder.

![](img/855329d412afe94041d9d66af91073f1_695_1.png)

### FIGURE 17-14

Within the main portion of the display, the control imageRotator1 is only a portion of the display. Two labels and two buttons have been added. These are currently unused but will be in this phase of the application's completion. In fact, if you just download and run this application, you'll find that the image doesn't match the final display. However, the goal here is to run the application, and if everything is working correctly you'll see something similar to what is shown in Figure 17-14.

## Creating a Custom Dependency Property

At this point we have a tool that supports one-way communication. In transforming this to a dependency property, the first example is going to use a read-only dependency property. Thus, in the sample code all of the event-specific code is now commented out. In its place a new read-only region is added. (Note that in the final sample code that region is also commented out, replaced by a new read-write dependency property.)
