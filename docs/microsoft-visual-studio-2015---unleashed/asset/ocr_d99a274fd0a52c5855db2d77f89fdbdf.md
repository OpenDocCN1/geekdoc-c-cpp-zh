Angular directive ng-click to bind code from the button to a method in the app.

# LISTING 25.2 The tab-chats.html Template Page Built with Angular-Ionic

Click here to view code image

```
<ion-view view-title="Chats">
<ion-content>
<ion-list>
<ion-item class="item-remove-animate item-avatar
item-icon-right"
ng-repeat="chat in chats" type="item-
text-wrap"
href="#/tab/chats/{{chat.id}}">
<img ng-src="{{chat.face}}">
<h2>{{chat.name}}</h2>
<p>{{chat.lastText}}</p>
<i class="icon ion-chevron-right icon-
accessory"></i>
<ion-option-button class="button-assertive"
ng-click="remove(chat)">
Delete
</ion-option-button>
</ion-item>
</ion-list>
</ion-content>
</ion-view>
```

The page shown in Listing 25.2 is loaded by the Angular UI router found inside app.js. The code for loading this page is as follows. Notice that it uses a url route (/chats) to point to the actual page using templateUrl. It then uses controller to bind the controller to the template.

Click here to view code image

```
.state('tab.chats', {
url: '/chats',
views: {
'tab-chats': {
templateUrl: 'templates/tab-chats.html',
controller: 'ChatsCtrl'
}
}
})
```

This is the standard way most Angular and Ionic Cordova apps are built. We will further examine this application pattern as we build on the tabs template throughout the rest of this chapter.