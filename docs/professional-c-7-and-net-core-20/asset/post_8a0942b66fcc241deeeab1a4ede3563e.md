
### Configuring with ASP.NET Core 955
- Reading the Configuration 956
- Changing Configuration Providers 957
- Different Configurations Based on the Environment 960

### Summary 961

## CHAPTER 31: ASP.NET CORE MVC 963

### Setting Up Services for ASP.NET Core MVC 963

### Defining Routes 965
- Adding Routes 966
- Using Route Constraints 966

### Creating Controllers 967
- Understanding Action Methods 967
- Using Parameters 968
- Returning Data 968
- Working with the Controller Base Class and POCO Controllers 970

### Creating Views 972
- Passing Data to Views 972
- Understanding Razor Syntax 973
- Creating Strongly Typed Views 974
- Defining the Layout 975
- Using a Default Layout Page 976
- Using Sections 977
- Defining Content with Partial Views 979
- Using Partial Views from Server-Side Code 980
- Returning Partial Views from the Controller 981
- Working with View Components 982
- Using Dependency Injection in Views 985
- Importing Namespaces with Multiple Views 985

### Receiving Data from the Client 985
- Model Binder 987
- Annotations and Validation 988

### Working with HTML Helpers 989
- Getting to Know Tag Helpers 995
- Activating Tag Helpers 995
- Using Anchor Tag Helpers 995
- Using Label Tag Helpers 996
- Using Input Tag Helpers 997
- Using a Form with Validation 998
- Environment Tag Helper 999
- Creating Custom Tag Helpers 1001
- Creating Elements with Tag Helpers 1002

### Implementing Action Filters 1006

### Creating a Data-Driven Application 1007
- Defining a Model 1008
- Creating a Database 1009
- Creating a Service 1011
- Creating a Controller 1012
- Creating Views 1016

### Implementing Authentication and Authorization 1019
- Storing and Retrieving User Information 1019
- Starting Up the Identity System 1020
- Performing User Registration 1020
- Setting Up User Login 1023
- Authenticating Users 1024
- Authenticating Users with Azure Active Directory 1024
- Creating the Azure Active Directory B2C Tenant 1025
- Creating the ASP.NET Core Web Application with Azure AD B2C 1026

### Razor Pages 1029
- Creating a Razor Pages Project 1030
- Implementing Data Access 1031
- Using Inline Code 1032
- Using Inline Code with a Page Model 1035
- Using Code-Behind 1036
- Page Parameters 1037

### Summary 1038

## CHAPTER 32: WEB API 1039
- Overview 1039
- Creating Services 1040
- Defining a Model 1041
- Creating a Service 1041
- Creating a Controller 1044
- Changing the Response Format 1046
- REST Results and Status Codes 1046
- Creating an Async Service 1047
- Creating a .NET Client 1049
- Sending GET Requests 1050
- Receiving XML from the Service 1055
- Sending POST Requests 1056
- Sending PUT Requests 1057
- Sending DELETE Requests 1058
- Writing to the Database 1058
- Using EF Core 1059
- Creating the Data Access Service 1060
- Creating Metadata with the OpenAPI or Swagger 1061
- Creating and Using OData Services 1067
- Creating a Data Model 1068
- Creating the Database 1069
- OData Startup Code 1070
- Creating the OData Controller 1071
- OData Query 1072
- Using Azure Functions 1074
- Creating Azure Functions 1074
- Using a Dependency Injection Container 1076
- Implementing GET, POST, and PUT Requests 1077
- Running the Azure Function 1078
- Summary 1080

## PART IV: APPS

## CHAPTER 33: WINDOWS APPS 1083
- Introducing Windows Apps 1083
- Windows Runtime 1084
- Hello, Windows 1084
- Application Manifest 1086
- Application Startup 1088
- Main Page 1089
- Intro to XAML 1091
- XAML Standard 1092
- Mapping Elements to Classes 1092
- Using Custom .NET Classes with XAML 1093
- Setting Properties as Attributes 1094
- Using Properties as Elements 1094
- Dependency Properties 1094
- Creating a Dependency Property 1096
- Value Changed Callbacks and Events 1096
- Routed Events 1097
- Attached Properties 1098
- Markup Extensions 1100
- Custom Markup Extensions 1101
- Conditional XAML 1102

### Controls 1104
- Framework-Derived UI Elements 1105
- Presenters 1106
- Parallax 1107
- Control-Derived Controls 1109
- Using a TextBox 1111
- Selecting a Date 1111
- Range Controls 1116
- Progress Bar 1117
- Slider 1118
- Content Controls 1118
- Buttons 1119
- Replacing the Content of the Button 1120
- Linking with the HyperlinkButton 1120
- Items Controls 1120
- Flyouts 1121

### Data Binding 1121
- Change Notification with INotifyPropertyChanged 1122
- Creating a List of Books 1124
- List Binding 1124
- Binding Events to Methods 1125
- Using Data Templates and the Data Template Selector 1126
- Binding Simple Objects 1128
- Value Conversion 1130

### Navigation 1131
- Navigating to the Initial Page 1131
- Overriding Page Class Navigation 1133
- Navigating Between Pages 1133
- Back Button 1134
- Hub 1135
- Pivot 1138
- NavigationView 1139

### Layout Panels 1144
- StackPanel 1144
- Canvas 1145
- Grid 1145
- VariableSizedWrapGrid 1146
- RelativePanel 1149
- Adaptive Triggers 1150
- XAML Views 1153
- Deferred Loading 1153
- Summary 1155

## CHAPTER 34: PATTERNS WITH XAML APPS 1157

### Why MVVM? 1157
### Defining the MVVM Pattern 1158
### Sharing Code 1160
### Using API Contracts with the Universal Windows Platform 1160
### Working with Shared Projects 1162
### Working with .NET Standard Libraries 1163
### Sample Solution 1165
### Models 1165
### Implementing Change Notification 1166
### Using the Repository Pattern 1166
### Services 1168
### View Models 1170
### Using IEditableObject 1172
### Concrete View Model Implementations 1173
### Commands 1174
### Services, ViewModels, and Dependency Injection 1176
### Views 1177
### Opening Dialogs from View Models 1180
### Navigation Between Pages 1181
### Adaptive User Interfaces 1185
### Showing Progress Information 1187
### Using Actions in List Items 1188
### Messaging Using Events 1191
### Using a Framework 1193
### Summary 1193

## CHAPTER 35: STYLING WINDOWS APPS 1195

### Styling 1196
### Shapes 1196
### Geometry 1198
### Geometries Using Segments 1198
### Geometries Using Path Markup 1199

### Transformation 1200
- Scaling 1200
- Translating 1201
- Rotating 1201
- Skewing 1201
- Transforming with Groups and Composite Transforms 1201
- Transforming Using a Matrix 1202

### Brushes 1202
- SolidColorBrush 1202
- LinearGradientBrush 1202
- ImageBrush 1203
- AcrylicBrush 1203
- Reveal Brushes 1205

### Styles and Resources 1206
- Styles 1206
- Resources 1207
- Accessing Resources from Code 1208
- Resource Dictionaries 1209
- Theme Resources 1210
- Defining Theme Resources 1211
- Selecting a Theme 1211

### Templates 1212
- Control Templates 1212
- Data Templates 1217
- Styling a ListView 1218
- DataTemplate for ListView Items 1219
- Item Container Style 1219
- Items Panel 1220
- List View Control Template 1221

### Animations 1222
- Timeline 1222
- Easing Functions 1224
- Keyframe Animations 1232
- Transitions 1233
- Reposition Transition 1233
- Pane Transition 1233
- Transitions for Items 1234

### Visual State Manager 1235
- Predefined States with Control Templates 1236
- Defining Custom States 1237
- Setting Custom States 1238

### Summary 1238

## CHAPTER 36: ADVANCED WINDOWS APPS 1239
- Overview 1240
- App Lifetime 1240
- Application Execution States 1240
- Navigation Between Pages 1241
- Navigation State 1243
- Suspending the App 1243
- Activating the App from Suspension 1245
- Testing Suspension 1245
- Page State 1246
- Sharing Data 1249
- Sharing Source 1249
- Sharing Target 1252
- App Services 1259
- Creating the Model 1260
- Creating a Background Task for App Service Connections 1261
- Registering the App Service 1262
- Calling the App Service 1263
- Advanced Compiled Binding 1265
- Compiled Data Binding Lifetime 1265
- Binding to Methods 1266
- Phasing with x:Bind 1268
- Using Text 1273
- Using Fonts 1274
- Inline and Block Elements 1275
- Using Overflow Areas 1278
- Inking 1281
- AutoSuggest 1286
- Summary 1289

## CHAPTER 37: Xamarin.Forms 1291
- Starting with Xamarin Development 1291
- Architecture Xamarin with Android 1292
- Architecture Xamarin with iOS 1293
- Xamarin.Forms 1294
- Tools for Xamarin Development 1294
- Android 1294
- iOS 1296
- Visual Studio 2017 1297
- Visual Studio for Mac 1297
- Visual Studio App Center 1297
