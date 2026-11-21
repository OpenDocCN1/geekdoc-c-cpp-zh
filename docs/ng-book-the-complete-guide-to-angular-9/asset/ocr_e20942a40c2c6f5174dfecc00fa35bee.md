```
```typescript
import { ImagesListComponent } from "./components/images-list-component/images.list.component";
import { ImageComponent } from "./components/image-component/image.component";
export const routes = [
  { path: "", component: ImagesListComponent },
  { path: "image-component/:photoId", component: ImageComponent },
];
export const navigatableComponents = [
  ImagesListComponent,
  ImageComponent
];
```
```

In the above code, both the ImagesListComponent and ImageComponent classes were imported. The routes define how to navigate to each of the classes and what data can be passed. The ImagesListComponent has an empty path which represents the default, or first page that loads when the application starts. The ImageComponent has a path with one URL parameter which represent a piece of data that can be passed from the ImagesListComponent page to the ImageComponent page.

Without getting too far ahead of ourselves, the photo_id represents the photo we wish to load in the second page. This is a piece to the Flickr API.

The app/app.routing.ts file needs to be imported and added to the project's @NgModule block. In our project's app/app.module.ts file and include the following TypeScript code:

```
```typescript
import { NativeScriptModule } from "nativescript-angular/platform";
import { NgModule } from "@angular/core";
import { NativeScriptFormsModule } from "nativescript-angular/forms";
import { NativeScriptHttpModule } from "nativescript-angular/http";
import { NativeScriptRouterModule } from "nativescript-angular/router";
import { registerElement } from "nativescript-angular/element-registry";
import { AppComponent } from "./app.component";
import { routes, navigatableComponents } from "./app.routing";
@NgModule({
  imports: [
```
```