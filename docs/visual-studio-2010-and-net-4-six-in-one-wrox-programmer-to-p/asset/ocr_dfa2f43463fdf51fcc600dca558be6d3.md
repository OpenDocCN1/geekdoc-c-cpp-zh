Because you only need the dependencies to be satisfied at run-time (that is what the executionDependencies are used for), the Loader can even parallelize the download of the files. If you want to ensure that the dependencies are already available when the script file is loaded, you must force the Loader to switch to serial downloading, and use the dependencies property just like the jQuery and jQuery Validate Library do (code snippet copied from Start.debug.js):

```
loader.defineScripts(
    null,
    [
        {
            name: "jQuery",
            releaseUrl: ajaxPath + "jquery/jquery-1.3.2.min.js",
            debugUrl: ajaxPath + "jquery/jquery-1.3.2.js",
            isLoaded: !!(window.jQuery)
        },
        {
            name: "jQueryValidate",
            releaseUrl: ajaxPath + "jquery.validate/1.5.5/jquery.validate.min.js",
            debugUrl: ajaxPath + "jquery.validate/1.5.5/jquery.validate.js",
            dependencies: ["jQuery"],
            isLoaded: !!(window.jQuery && jQuery.fn.validate)
        }
    ]
);
```

Because you are already familiar with the concept of the split script files, you know that this granular approach can reduce the total byte size of the scripts downloaded to the client. On the other hand, if there are quite a lot of individual files that should be downloaded, the separate HTTP connections may cause a notable delay at page load time, and may degrade the overall performance. Many JavaScript experts recommend using fewer (but larger) scripts files to minimize the overhead added by the HTTP transport. As always, you must balance between the two approaches based on your unique needs.

If you use script combining on the server, you can use the contains property in the metadata to inform the Script Loader that a single file contains multiple features, like Microsoft does with the MicrosoftAjax.js (code snippet copied from Start.debug.js):

```
{
    name: "MicrosoftAjax",
    releaseUrl: "* /MicrosoftAjax.js*",
    debugUrl: "* /MicrosoftAjax.debug.js*",
    executionDependencies: ["*"],
    contains: ["Core", "ComponentModel", "History",
    "*Serialization*", "Network*",
    "*WebServices*", "Globalization*"]
}
```

If you have a page that requires the Core, the ComponentModel, the History, the Serialization, the Network, the WebServices, and also the Globalization features, and you reference all of them in a single Sys.require call. The Script Loader realizes that it is better to download the same content in a single composite script, and downloads only MicrosoftAjax.js, instead of downloading seven