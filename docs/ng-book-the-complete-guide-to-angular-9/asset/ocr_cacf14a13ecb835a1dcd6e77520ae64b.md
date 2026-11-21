This means we need to create our own token that we'll use for injecting the store. Thankfully, Angular makes this easy to do. Let's create this token in it's own file so that way we can import it from anywhere in our application;

```
code/redux/redux-chat/redux-counter/src/app/app.store.ts

export const AppStore = new InjectionToken('App.store');
```

Here we have created a const AppStore which uses the InjectionToken class from Angular. InjectionToken is a better choice than injecting a string directly because it helps us avoid collisions.

Now we can use this token AppStore with provide. Let's do that now.

# Bootstrapping the App

Back in app.module.ts, let's create the NgModule we'll use to bootstrap our app:

```
code/redux/redux-chat/redux-counter/src/app/app.module.ts

import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';
import { AppStoreProviders } from './app.store';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [ AppStoreProviders ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```