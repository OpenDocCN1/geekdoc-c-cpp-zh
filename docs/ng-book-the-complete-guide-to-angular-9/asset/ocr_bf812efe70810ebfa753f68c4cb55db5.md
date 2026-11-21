```
<ListView [items]="photos" row="0" col="0" class="list-group" (itemTap)="centerMap($event)"
)>
<template let-item="item">
    <GridLayout columns="auto, *" * rows="auto" class="list-group-item">
        <Image [src]="item.urls.q" width="50" height="50" col="0" class="thumb-img-rou
nded"></Image>
        <StackLayout row="0" col="1">
            <Label [text]="item.distance + ' away'" class="list-group-item-heading"></
            <Label [text]="item.title" class="list-group-item-text" textWrap="true"></L
        </StackLayout>
    </GridLayout>
</template>
</ListView>
```

Each row of the ListView will have two columns and an automatically sized row height. The first column of the list row will be the image returned from the Flickr API and the second column will have stacked text which includes the photo title and the humanized distance.

```
<ContentView row="1" cols="0">
    <Mapbox
        accessToken="{{ mapboxKey }}"
        mapStyle="streets"
        zoomLevel="17"
        hideLogo="true"
        showUserLocation="true"
        (mapReady)="onMapReady($event)">
    </Mapbox>
</ContentView>
```

The Mapbox calls the onMapReady function and uses the mapboxKey found in the configuration file. Other default properties are used as well.

The first, and default, page of the application is now complete. However, a page for showing the picture still needs to be completed. This is the page navigated to after tapping a marker on the map.