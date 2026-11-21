```
tns plugin add nativescript-mapbox
```

The Mapbox plugin for NativeScript has its own set of available HTML markup tags. To expose these tags in an Angular application, they must be registered in the project's app/app.module.ts file like so:

```
import { registerElement } from "nativescript-angular/element-registry";
var map = require("nativescript-mapbox");
registerElement("Mapbox", () => map.Mapbox);
```

Once registered, the <Mapbox> tag can be used within HTML files. However, Mapbox requires a valid API token in order to be used.

Register for an API token via the Mapbox Developers Page162.

![](bbox=[0.133, 0.438, 0.866, 0.762])

Let's store the value of the mapbox access_token open the project's app/config.js file. This is the same file where we added the Flickr API information. Modify this file to look like the following: