```
double longitude = currentLocation
.getQualifiedCoordinates().getLongitude();

double latitude = currentLocation
.getQualifiedCoordinates().getLatitude();
}
catch (final Exception e) (
// handle error
}
```

# BLACKBERRY DISTRIBUTION

Distribution is one of the biggest issues that new mobile developers face. Most of the issues that revolve around distribution are when a client asks for an app to be created that only their employees can access. Network administrators at medium to large companies control exactly what software is installed on every employee's computer, and it's only natural that they want to control what apps are installed on their phones as well. Blackberry has always been very friendly to the enterprise, and most of the distribution methods, listed here, have the enterprise in mind:

+   Over-the-Air: A Blackberry app can be placed on a website where users are directed to download it. This is a great for apps created for the enterprise where the users' phones are not controlled by a Blackberry Enterprise server.

+   Desktop: Blackberry apps can be installed from the Blackberry Desktop Manager when the device is connected to the computer via a USB cable. This method is good to get the app on a few phones, perhaps for testing purposes.

+   BlackBerry App World: In 2009 BlackBerry released the App World to the public. This is a central location for BlackBerry users to discover your app. The App World takes a lot of the headache out of deployment issues with BlackBerry and is the recommended solution when your app will be available to the public.

+   BlackBerry Enterprise Server: Many companies that have fully embraced the Blackberry technologies have a Blackberry Enterprise Server (BES), which allows IT staff to manage multiple phones in one server environment. BES allows apps to be installed/removed remotely.

# SUMMARY

This chapter walked through two of the development methods that you can use for creating BlackBerry applications. BlackBerry Java and WebWorks both offer unique and compelling reasons for using them, with both having upsides and downsides. Deciding which method to use can be a frustrating process, but ultimately depends on the needs of your app.