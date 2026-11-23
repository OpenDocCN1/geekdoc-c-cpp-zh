Backward compatibility is in full effect with these elements, so you don't have to worry about forms breaking in older browsers. If a browser doesn't recognize an input type, it just falls back to a regular text input field. There's no reason not to use these input types in a mobile web app to provide a better user experience.

New form attributes have also been introduced to help replace common JavaScript widgets:

+   required: Can be placed on <textarea> and most input fields; browsers won't allow the form to be submitted if the field is empty.

+   placeholder: Puts default text in the input box that automatically clears once the user's focus is on that field.

+   min and max: Constrains the range of values that can be entered in a field, such as a number or date range.

+   multiple: When used on an input type such as e-mail, allows multiple addresses to be added in a comma-separated format.

+   step: When used on a spinner, can control the increment of options that are shown.

# Offline Storage

HTML5 offline storage provides a way to save data on the client side even when there is no Internet connection. Once data has been downloaded to the device, a manifest file can be used to cache files locally, such as options and actions the user made. When the Internet connection is restored the data can synchronize back to the server. Data cannot be downloaded from the server if the Internet connection is lost, but many aspects of a mobile web app experience can continue unchanged with offline storage. This is an important element for behaving more like a native mobile app, because many apps don't require an Internet connection to fully function.

# The Cache Manifest

A manifest tells the browser what it needs to store on its local cache. Once the browser has stored the files in its cache, the web app can continue to use the files when the user is offline. The manifest can also specify files that should not be cached, and provide fallbacks when assets are missing.

To get started, simply add the manifest attribute to the <html> element, and point it to the file containing your application manifest:

```
<html lang="en" manifest="/webapp.manifest">
```

Your manifest file must begin with a declaration of CACHE MANIFEST, which tells your browser that what follows is the source to a manifest file. Next, the files are listed within categories, also known as namespaces.

```
CACHE MANIFEST

CACHE:
index.html
myscripts.js
```