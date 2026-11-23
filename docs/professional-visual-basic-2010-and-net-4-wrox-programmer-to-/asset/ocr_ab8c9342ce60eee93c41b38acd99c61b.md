the parent. However, traditionally, without declaring a default height and width for a control, your design surface was unusable. Because data isn't typically available in Design view, controls resize down to nothing visually. These attributes enable you to define the design surface such that at runtime the control will respond dynamically to the area available.

Now that you have completed your work in XAML, it's time for some code to accompany your control. As you can imagine, this WPF control is fairly simple in that you merely want it to display an image. This means you need a property that represents the path to the image to be displayed, some logic to load that image, the capability to respond to changes in size, and, for the purposes of custom code, the capability to prevent increasing the size of the image beyond its original size.

To meet these requirements you add a public property Image to your control that represents the path to the image that will be loaded. Within the Set logic for this property, you load the image. As noted in the following code block, the internal value has been set to a specific picture, but to be thorough, take a minute to review the accessors.

The Get and Set property accessors have been defined, and the Set accessor is customized. Note that after assigning the path for the current image to the internal value, this accessor then creates a new local image object and attempts to load the selected image path as a bitmap. WPF comes with converters for several common image types, but because this is demo code, no real checking is done to ensure the validity of the path passed in.

Thus, this logic is located within a Try ... Catch block; and if the image load fails, the image value in the control is set to nothing. However, if a valid image path is provided, then the code loads the image and calls the local ResizeMargins method to handle adding margins based on the size of the image. Similarly, the SizeChanged event is handled in this code, and it calls the same private method to ensure that the image is not stretched beyond its original size.

```
Public Class UserControl1
    ' The default directory and image path are native to Windows 7.
    ' On other operating systems you'll need to select an appropriate directory.
    Private ImagePath As String = "C:\Users\Public\Pictures\Sample Pictures "

    Public Property Image() As String
        Get
            Return ImageSource
        End Get
        Set(ByVal value As String)
            SetImageValue = value
            Dim image As BitmapImage
            Try
                image = New Windows.Media.Imaging.BitmapImage( _
                    New Uri("file:/// " & ImageSource))
                ' Add any path validation prior to trying to load the selected file...
                ImageSource = image
                ' resize Margins if appropriate
                ResizeMargins(Image)
            Catch
                Image1.Source = Nothing
            End Try
        End Set
    End Property

    Private Sub UserControl1_SizeChanged(ByVal sender As Object, _
        ByVal e As System.Windows.SizeChangedEventArgs) Handles Me.SizeChanged
        If Image1.Source IsNot Nothing Then
            ResizeMargins(CType(Image1.Source, Windows.Media.Imaging.BitmapImage))
        End If
    End Sub

    Public Sub ResizeMargins(ByVal image As Windows.Media.Imaging.BitmapImage)
        ' actualheight and actualwidth represent the size of the image control
```