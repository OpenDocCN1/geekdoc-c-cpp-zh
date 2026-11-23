```
```javascript
var dataStore = document.getElementById("dataStore");
dataStore.setAttribute("name", "Nicholas");
dataStore.setAttribute("book", "Professional JavaScript");
dataStore.save("BookInfo");
```
```

In this code, two pieces of information are saved on the `<div>` element. After `setAttribute()` is used to store that data, the `save()` method is called with a data store name of `*BookInfo*`. The next time the page is loaded, you can use the `load()` method with the data store name to retrieve the data as follows:

```
```javascript
dataStore.load("BookInfo");
alert(dataStore.getAttribute("name"));    //"Nicholas"
alert(dataStore.getAttribute("book"));    //"Professional JavaScript"
```
```

The call to `load()` retrieves all of the information from the "BookInfo" data store and makes it available on the element; the information is not available until explicitly loaded. If `getAttribute()` is called for a name that either doesn't exist or hasn't been loaded, then `null` is returned.

You can explicitly remove data from the element by using the `removeAttribute()` method and passing in the attribute name. Once removed, `save()` must be called again, to commit the changes as shown here:

```
```javascript
dataStore.removeAttribute("name");
dataStore.removeAttribute("book");
dataStore.save("BookInfo");
```
```

This code removes two data attributes and then saves those changes to the cache.

The accessibility restrictions on Internet Explorer user data are similar to the restrictions on cookies. In order to access a data store, the page on which the script is running must be from the same domain, on the same directory path, and using the same protocol as the script that saved data to the store. Unlike with cookies, you cannot change accessibility restrictions on user data to a wider range of consumers. Also unlike cookies, user data persists across sessions by default and doesn't expire; data needs to be specifically removed using `removeAttribute()` in order to free up space.

> > As with cookies, Internet Explorer user data is not secure and should not be used to store sensitive information.