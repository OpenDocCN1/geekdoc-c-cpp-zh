```
code/nativescript/photos-near-me/app/models/getInfoResponse.ts
1 interface Owner {
2     username: string;
3     realname: string;
4 }
5 
6 export class GetInfoResponse {
7     owner: Owner;
8     farm: number;
9     server: number;
10    secret: string;
11    id: number;
12    url: string;
13 }
```

The above represents the data that is returned from the Flickr flickr.photos.getInfo RESTful endpoint. The data makes it possible to obtain an image file along with holding information about that image file.

The second model we need is for Flickr search data. Create an app/models/photosSearchResponse.ts file with the following TypeScript code:

```
code/nativescript/photos-near-me/app/models/photosSearchResponse.ts
1 export class PhotosSearchResponse {
2     id: string;
3     owner: string;
4     secret: string;
5     server: number;
6     title: string;
7     latitude: string;
8     longitude: string;
9     datetaken: string;
10    url_t: string;
11    url_m: string;
12    url_l: string;
13    url_n: string;
14    distance: string;
15 
16    constructor() {
17        this.url_n = "";
18    }
19 }
```