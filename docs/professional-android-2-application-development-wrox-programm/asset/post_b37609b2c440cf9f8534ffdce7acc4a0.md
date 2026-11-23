
### Introducing SQLite 210

### Cursors and Content Values 211

### Working with SQLite Databases 211

- Opening the SQLiteOpenHelper 214
- Opening and Creating Databases without SQLiteHelper 215
- Android Database Design Considerations 215
- Querying a Database 215
- Extracting Results from a Cursor 216
- Adding, Updating, and Removing Rows 217
- Inserting New Rows 217
- Updating a Row 218
- Deleting Rows 218
- Saving Your To-Do List 218

### Creating a New Content Provider 224

- Exposing Access to the Data Source 225
- Registering Your Provider 227

### Using Content Providers 227

- Introducing Content Resolvers 227
- Querying for Content 228
- Adding, Updating, and Deleting Content 228
- Inserts 228
- Deletes 229
- Updates 229
- Accessing Files in Content Providers 230

### Creating and Using an Earthquake Content Provider 230

- Creating the Content Provider 230
- Using the Provider 236

### Native Android Content Providers 238

- Using the Media Store Provider 239
- Using the Contacts Provider 240
- Introducing the Contacts Contract Content Provider 240
- Reading Contact Details 240
- Modifying and Augmenting Contact Details 243
- Summary 244

## CHAPTER 8: MAPS, GEOCODING, AND LOCATION-BASED SERVICES 245

- Using Location-Based Services 246
- Configuring the Emulator to Test Location-Based Services 246
- Updating Locations in Emulator Location Providers 246
- **Selecting a Location Provider** 247
- Finding the Available Providers 248
- Finding Location Providers Using Criteria 248

- **Finding Your Location** 249
- "Where Am I?" Example 250
- Tracking Movement 252
- Updating Your Location in 'Where Am I?' 253

- **Using Proximity Alerts** 255

- **Using the Geocoder** 256
- Reverse Geocoding 257
- Forward Geocoding 258
- Geocoding 'Where Am I?' 259

- **Creating Map-Based Activities** 260
- Introducing Map View and Map Activity 260
- Getting Your Maps API Key 261
- Getting Your Development/Debugging MD5 Fingerprint 261
- Getting your Production/Release MD5 Fingerprint 262
- Creating a Map-Based Activity 262
- Configuring and Using Map Views 263
- Using the Map Controller 264
- Mapping 'Where Am I?' 265
- Creating and Using Overlays 268
- Creating New Overlays 268
- Introducing Projections 269
- Drawing on the Overlay Canvas 269
- Handling Map Tap Events 270
- Adding and Removing Overlays 271
- Annotating 'Where Am I?' 271
- Introducing My Location Overlay 275
- Introducing Itemized Overlays and Overlay Items 275
- Pinning Views to the Map and Map Positions 278

- **Mapping Earthquakes Example** 279

- **Summary** 284

## CHAPTER 9: WORKING IN THE BACKGROUND 285

- **Introducing Services** 286
- Creating and Controlling Services 287
- Creating a Service 287
- Registering a Service in the Manifest 289
- Self-Terminating a Service 289
- Starting, Controlling, and Interacting with a Service 290
- An Earthquake Monitoring Service Example 290
- Binding Activities to Services 297
- Prioritizing Background Services 299

### Using Background Threads 300

- Using AsyncTask to Run Asynchronous Tasks 301
- Creating a New Asynchronous Task 301
- Running an Asynchronous Task 302
- Moving the Earthquake Service to a Background Thread Using AsyncTask 303
- Manual Thread Creation and GUI Thread Synchronization 304
- Creating a New Thread 304
- Using the Handler for Performing GUI Operations 304

### Let's Make a Toast 306

- Customizing Toasts 306
- Using Toasts in Worker Threads 308

### Introducing Notifications 309

- Introducing the Notification Manager 310
- Creating Notifications 310
- Creating a Notification and Configuring the Status Bar Icon 310
- Configuring the Extended Status Notification Display 311
- Triggering Notifications 313
- Adding Notifications and Toasts to the Earthquake Monitor 314

### Advanced Notification Techniques 316

- Using the Defaults 317
- Making Sounds 317
- Vibrating the Phone 317
- Flashing the Lights 318
- Ongoing and Insistent Notifications 319

### Using Alarms 320

- Setting Repeating Alarms 322
- Using Repeating Alarms to Update Earthquakes 323

### Summary 325

## CHAPTER 10: INVADING THE PHONE-TOP 327

- Introducing Home-Screen Widgets 328

### Creating App Widgets 328

- Creating the Widget Layout 329
- Widget Design Guidelines 329
- Supported Widget Views and Layouts 330
- Defining Your Widget Settings 331
- Creating Your Widget Intent Receiver and Adding It to the Application Manifest 332
- Introducing Remote Views and the App Widget Manager 333
- Creating Remote Views and Using the App Widget Manager to Apply Them 333
- Using a Remote View within the App Widget Provider's onUpdate Handler 334
- Using Remote Views to Modify UI 335
- Making Your Widgets Interactive 335
- Refreshing Your Widgets 337
- Using the Minimum Update Rate 337
- Listening for Intents 338
- Using Alarms 339
- Creating and Using a Widget Configuration Activity 340

### Creating an Earthquake Widget 341

- Introducing Live Folders 346
- Creating Live Folders 346
- Live Folder Content Providers 347
- Live Folder Activity 348
- Creating an Earthquake Live Folder 349

### Adding Search to Your Applications and the Quick Search Box 351

- Adding Search to Your Application 351
- Creating a Search Activity 352
- Responding to Search Queries from a Content Provider 353
- Surfacing Search Results to the Quick Search Box 355
- Adding Search to the Earthquake Example 355

### Creating Live Wallpaper 358

- Creating a Live Wallpaper Definition Resource 359
- Creating a Wallpaper Service 359
- Creating a Wallpaper Service Engine 360
- Summary 361

## CHAPTER 11: AUDIO, VIDEO, AND USING THE CAMERA 363

### Playing Audio and Video 364

- Introducing the Media Player 364
- Preparing Audio for Playback 365
- Packaging Audio as an Application Resource 365
- Initializing Audio Content for Playback 365
- Preparing for Video Playback 366
- Playing Video Using the Video View 367
- Setting up a Surface for Video Playback 367
- Initializing Video Content for Playback 369
- Controlling Playback 370
- Managing Media Playback Output 370

### Recording Audio and Video 371

- Using Intents to Record Video 371
- Using the Media Recorder 372
- Configuring and Controlling Video Recording 373
- Previewing Video Recording 374

### Using the Camera and Taking Pictures 375

- Using Intents to Take Pictures 375
- Controlling the Camera and Taking Pictures 377
- Controlling and Monitoring Camera Settings and Image Options 377
- Monitoring Auto Focus 379
- Using the Camera Preview 379
- Taking a Picture 381
- Reading and Writing JPEG EXIF Image Details 381

### Adding New Media to the Media Store 382

- Using the Media Scanner 382
- Inserting Media into the Media Store 383

### Raw Audio Manipulation 384

- Recording Sound with Audio Record 384
- Playing Sound with Audio Track 385

### Speech Recognition 386

### Summary 388

## CHAPTER 12: TELEPHONY AND SMS 389

### Telephony 390

- Launching the Dialer to Initiate Phone Calls 390
- Replacing the Native Dialer 390
- Accessing Phone and Network Properties and Status 392
- Reading Phone Device Details 392
- Reading Data Connection and Transfer State 392
- Reading Network Details 393
- Reading SIM Details 394
- Monitoring Changes in Phone State, Phone Activity, and Data Connections 395
- Monitoring Incoming Phone Calls 396
- Tracking Cell Location Changes 396
- Tracking Service Changes 397
- Monitoring Data Connectivity and Activity 398

### Introducing SMS and MMS 398

- Using SMS and MMS in Your Application 399
- Sending SMS and MMS from Your Application Using Intents and the Native Client 399
- Sending SMS Messages Manually 400
- Sending Text Messages 400
- Tracking and Confirming SMS Message Delivery 401
- Conforming to the Maximum SMS Message Size 402
- Sending Data Messages 403
- Listening for Incoming SMS Messages 403
- Simulating Incoming SMS Messages in the Emulator 405
- Handling Data SMS Messages 406
- Emergency Responder SMS Example 406
- Automating the Emergency Responder 415
- Summary 423

## CHAPTER 13: BLUETOOTH, NETWORKS, AND WI-FI 425

### Using Bluetooth 425

- Accessing the Local Bluetooth Device Adapter 426
- Managing Bluetooth Properties and State 427
- Being Discoverable and Remote Device Discovery 430
- Managing Device Discoverability 430
- Discovering Remote Devices 431
- Bluetooth Communications 433
- Opening a Bluetooth Server Socket Listener 434
- Selecting Remote Bluetooth Devices for Communications 435
- Opening a Client Bluetooth Socket Connection 437
- Transmitting Data Using Bluetooth Sockets 438
- Bluetooth Data Transfer Example 439

### Managing Network Connectivity 448

- Introducing the Connectivity Manager 448
- Reading User Preferences for Background Data Transfer 449
- Monitoring Network Details 450
- Finding and Configuring Network Preferences and Controlling Hardware Radios 451
- Monitoring Network Connectivity 451

### Managing Your Wi-Fi 452

- Monitoring Wi-Fi Connectivity 452
- Monitoring Active Connection Details 453
- Scanning for Hotspots 453
