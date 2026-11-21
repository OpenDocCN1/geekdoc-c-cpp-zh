

```csharp
[OperationContract]
[WebInvoke(Method = "POST", UriTemplate = "Create")]
void Create(Customer customer);

[OperationContract]
[WebInvoke(Method = "PUT", UriTemplate = "Update")]
void Update(Customer customer);
}
}
```

```xml
<system.serviceModel>
<services>
<service name="CustomerServices.CustomerProfile">
<endpoint address="" behaviorConfiguration="web" binding="webHttpBinding"
name="REST-based" contract="CustomerServices.ICustomerProfile" />
</services>
<behaviors>
<endpointBehaviors>
<behavior name="web">
<webHttp />
</behavior>
</endpointBehaviors>
<serviceBehaviors>
<behavior name="">
<serviceMetadata httpGetEnabled="true" httpsGetEnabled="true" />
<serviceDebug includeExceptionDetailInFaults="false" />
</behavior>
</serviceBehaviors>
</behaviors>
<protocolMapping>
<add binding="basicHttpsBinding" scheme="https" />
</protocolMapping>
<serviceHostingEnvironment aspNetCompatibilityEnabled="true"
multipleSiteBindingsEnabled="true" />
</system.serviceModel>
```

```csharp
string baseUri = "http://localhost:6795/CustomerProfile.svc/";
```

```csharp
HttpResponseMessage response = await hClient.GetAsync("GetList");
```

```csharp
HttpResponseMessage response = await hClient.GetAsync(
string.Format("get/{0}", id.ToString())));
```

```csharp
HttpResponseMessage response =
await hClient.PutAsJsonAsync("update", customer);
```

```csharp
string url = "http://localhost:6795/CustomerProfile.svc/Create";
```

```javascript
<script type="text/javascript">
$('#form-create').submit(function () {

//Clear result message.
$('#result').html("");

//Verify form is valid.
if ($('#form-create').valid()) {

//Create form Data to be converted to JSON.
var formData = {
    "Name": $('#Name').val(),
    "Email": $('#Email').val(),
    "OptInEmail": $('#OptInEmail').val(),
    "Notes": $('#Notes').val()
}

//Post the data as JSON and verify response code 200 - OK.
$.ajax({
    url: 'http://localhost:6795/CustomerProfile.svc/Create',
    type: 'POST',
    data: JSON.stringify(formData),
    dataType: 'json',
    contentType: 'application/json; charset=utf-8',
    processData: true,
    complete: function (response) {
    if (response.status == 200) {
    window.location = '/customer';
    } else {
    $('#result').html('Error saving customer.');
    }
    });
    return false;
    });
</script>
```

```csharp
System.Windows.Controls.Button btn = new Button();
btn.Content = "Push Me";
```

```xml
<Window x:Class="ContosoAvalon.Canvas"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Canvas" Height="300" Width="300">
<Canvas>
<Button Canvas.Left="102" Canvas.Top="11" Height="23" Name="button1"
Width="75">Button</Button>
<Button Canvas.Left="47" Canvas.Top="38" Height="23" Name="button2"
Width="75">Button</Button>
<Button Canvas.Right="46" Canvas.Top="38" Height="23" Name="button3"
Width="75">Button</Button>
<Button Canvas.Left="102" Canvas.Top="99" Height="23" Name="button4"
Width="75">Button</Button>
</Canvas>
</Window>
```

```xml
<Window x:Class="ContosoAvalon.DockPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Name="dockPanel1">
        <ToolBar DockPanel.Dock="Top">
            <Button BorderBrush="Black">Button1</Button>
        </ToolBar>
        <ToolBar DockPanel.Dock="Left" MaxWidth="75">
            <Button BorderBrush="Black">Button2</Button>
        </ToolBar>
        <Canvas>
            <TextBlock>Canvas</TextBlock>
        </Canvas>
    </DockPanel>
</Window>
```

```xml
<Window x:Class="ContosoAvalon.DockPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Name="dockPanel1">
        <Button DockPanel.Dock="Left">Left 1</Button>
        <Button DockPanel.Dock="Left">Left 2</Button>
        <Button DockPanel.Dock="Left">Left 3</Button>
        <Button DockPanel.Dock="Top">Top 1</Button>
        <Button DockPanel.Dock="Top">Top 2</Button>
        <Button DockPanel.Dock="Top">Top 3</Button>
    </DockPanel>
</Window>
```

```xml
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition/><ColumnDefinition/>
    <ColumnDefinition/><ColumnDefinition/>
    <ColumnDefinition/><ColumnDefinition/>
  </Grid.ColumnDefinitions>
</Grid>
```

```xml
<Grid>
<Grid.RowDefinitions>
<RowDefinition/>
<RowDefinition/>
<RowDefinition/>
</Grid.RowDefinitions>
</Grid>
```

```xml
<Window x:Class="ContosoAValon.Grid"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="Grid" Height="300" Width="300">
<Grid>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="80" ></ColumnDefinition>
<ColumnDefinition Width="**" ></ColumnDefinition>
<ColumnDefinition Width="**" ></ColumnDefinition>
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
</Grid.RowDefinitions>
</Grid>
</Window>
```

```xml
<Label Grid.Column="0" Grid.Row="0" Name=":/Label>
<Label Grid.Column="0" Grid.Row="1">Street:</Label>
<Label Grid.Column="0" Grid.Row="2">City:</Label>
<Label Grid.Column="0" Grid.Row="3">State:</Label>
<Label Grid.Column="0" Grid.Row="4">Postal code:</Label>
<Label Grid.Column="0" Grid.Row="5">Date Hired:</Label>

<TextBox Margin="5,5" BorderBrush="Gray" Grid.Column="1" Grid.Row="0" Grid.ColumnSpan="2"></TextBox>
<TextBox Margin="5,5" BorderBrush="Gray" Grid.Column="1" Grid.Row="1" Grid.ColumnSpan="2"></TextBox>
<TextBox Margin="5,5" BorderBrush="Gray" Grid.Column="1" Grid.Row="2" Grid.ColumnSpan="2"></TextBox>
<ComboBox Margin="5,5" Grid.Column="1" Grid.Row="3"></ComboBox>
<TextBox Margin="5,5" BorderBrush="Gray" Grid.Column="1" Grid.Row="4"> </TextBox>
<Label Grid.Column="1" Grid.Row="5">{Date}</Label>

<Button Margin="5,5" Grid.Column="1" Grid.Row="6">Ok</Button>
<Button Margin="5,5" Grid.Column="2" Grid.Row="6">Cancel</Button>
</Grid>
</Window>
```

```xml
<StackPanel>
    <Label>Format Options:</Label>
    <CheckBox Margin="4" Height="16" Name="checkBox1">Perform Fast Format</CheckBox>
    <CheckBox Margin="4" Height="16" Name="checkBox2">Verify After Format</CheckBox>
    <CheckBox Margin="4" Height="16" Name="checkBox3">Enable Large Partition Support</CheckBox>
    <Label>Drive Label:</Label>
    <TextBox Margin="10,0" BorderBrush="Gray" Height="23" Name="comboBox2" />
    <Button Margin="80,20" Height="23" Name="button1">Format</Button>
</StackPanel>
```

```xml
<Window.Resources>
    <Style x:Key="GradientButton" TargetType="Button">
        <Setter Property="Margin" Value="2"/>
        <Setter Property="BorderBrush" Value="White" />
        <Setter Property="FontFamily" Value="Segoe UI"/>
        <Setter Property="FontSize" Value="12px"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Foreground" Value="White" />
        <Setter Property="Background" >
            <Setter.Value>
                <LinearGradientBrush StartPoint="0,0" EndPoint="0,1" >
                    <GradientStop Color="Gray" Offset="0.2"/>
                    <GradientStop Color="DarkGray" Offset="0.85"/>
                    <GradientStop Color="Gray" Offset="1"/>
                </LinearGradientBrush>
            </Setter.Value>
        </Setter>
    </Style>
</Window.Resources>
```

```xml
<Button Style="{StaticResource GradientButton}" Height="38" Name="button1"
Width="100">OK</Button>
```

```xml
<Rectangle RadiusX="25" RadiusY="25" Width="100" Height="50" Stroke="Black" StrokeThickness="1" />
```

