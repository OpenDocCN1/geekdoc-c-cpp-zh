In a Flickr provider we can add logic to query for photos based on latitude and longitude information as well as get information about particular photos.

Before designing this provider it is a good idea to create a global configuration file for the application. This will prevent hard coded URL values, amongst other things, in the application.

Let's create a app/config.ts file and include the following:

```
export const Config = {
  Flickr: {
    CLIENT_ID: "FLICKR_CLIENT_ID_HERE",
    API_URL: "https://api.flickr.com/services/rest/?"
  }
};
```

Before using the Flickr API, an account needs to be created to obtain a client id. We'll head to https://www.flickr.com/services/api/161 and create an account.

![](bbox=[0.135, 0.495, 0.865, 0.815])