

## Spotify 面向活跃人群的音乐

Home Add

## Search

andre de sapato novo Search

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_0.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_1.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_2.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_3.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_4.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_5.png)

试用搜索

我们可以点击艺术家、曲目或专辑链接来导航到相应的路由。

### TrackComponent

对于曲目路由，我们使用 TrackComponent。它基本上显示曲目名称、专辑封面图片，并允许用户使用 HTML5 音频标签播放预览：

```
code/routes/music/src/app/track/track.component.html

<div *ngIf="track">
  <h1>{{ track.name }}</h1>
  <p>
    <img src="{{ track.album.images[1].url }}"/>
  </p>
  <p>
    <audio controls src="{{ track.preview_url }}"></audio>
  </p>
  <p><a href (click)="back()">Back</a></p>
</div>
```

像我们之前为搜索所做的那样，我们将使用 Spotify API。让我们重构 searchTrack 方法，并提取另外两个可重用的有用方法：

```
code/routes/music/src/app/spotify.service.ts

export class SpotifyService {
  static BASE_URL = "https://api.spotify.com/v1";

  constructor(private http: HttpClient) {}

  query(URL: string, params?: Array<string>): Observable<any> {
    let queryURL = `${SpotifyService.BASE_URL}${URL}`;
    if (params) {
      queryURL = `${queryURL}?${params.join("&")}`;
    }
    const apiKey = environment.spotifyApiKey;
    const headers = new HttpHeaders({
      Authorization: `Bearer ${apiKey}`
    });

    const options = {
      headers: headers
    };

    return this.http.request("GET", queryURL, options);
  }

  search(query: string, type: string): Observable<any> {
    return this.query("/search", ["q=${query}", "type=${type}"]);
  }
}
```

现在我们将这些方法提取到了 SpotifyService 中，注意 searchTrack 变得多么简单：

```
code/routes/music/src/app/spotify.service.ts

searchTrack(query: string): Observable<any> {
  return this.search(query, "track");
}
```

现在让我们创建一个方法，允许我们正在构建的组件根据曲目 ID 检索曲目信息：

```
code/routes/music/src/app/spotify.service.ts

getTrack(id: string): Observable<any> {
  return this.query("/tracks/${id}");
}
```

现在我们可以在 TrackComponent 的新 ngOnInit 方法中使用 getTrack 了：

### code/routes/music/src/app/track/track.component.ts

```
ngOnInit(): void {
  this.spotify
    .getTrack(this.id)
    .subscribe((res: any) => this.renderTrack(res));
}
```

其他组件的工作方式类似，并使用 SpotifyService 中的 get* 方法根据 ID 检索关于艺术家或曲目的信息。

### 总结音乐搜索

现在我们有一个功能相当完善的音乐搜索和预览应用。试着搜索几首你喜欢的曲子并试用一下！

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_312_0.png)

## 路由非你莫属

### 路由钩子

在更改路由时，我们有时可能想要执行某些操作。一个经典的例子是身份验证。假设我们有一个 **登录** 路由和一个 **受保护** 路由。

我们希望只有在登录页面提供了正确的用户名和密码时，才允许应用进入 **受保护** 路由。

为了做到这一点，我们需要挂钩到路由的生命周期，并在 **受保护** 路由被激活时请求通知。然后我们可以调用身份验证服务，询问用户是否提供了正确的凭据。

为了检查组件是否可以被激活，我们在路由配置的 `canActivate` 键中添加一个 **守卫类**。

让我们重新审视我们的初始应用程序，添加登录和密码输入字段以及一个新的 **受保护** 路由，该路由仅在我们提供特定用户名和密码组合时才有效。

> > 示例代码 本节中的示例代码基于第一部分，可在示例代码的 routes/routing 文件夹中找到。该文件夹包含一个 README.md，其中提供了构建和运行项目的说明。

### AuthService

让我们创建一个非常简单且最小的服务实现，负责资源的身份验证和授权：

```
code/routes/routing/src/app/auth.service.ts
import { Injectable } from '@angular/core';

@Injectable()
export class AuthService {
  login(user: string, password: string): boolean {
    if (user === 'user' && password === 'password') {
      localStorage.setItem('username', user);
      return true;
    }

    return false;
  }
}
```

如果提供的 user/password 对分别等于 'user' 和 'password'，login 方法将返回 true。此外，当匹配时，它将使用 localStorage 保存用户名。这也将作为一个标志，用于指示是否有活跃的登录用户。

> > 如果你不熟悉，localStorage 是 HTML5 提供的键/值对，允许你在浏览器中持久化信息。API 非常简单，基本上允许设置、检索和删除项目。有关更多信息，请参阅 MDN 上的 Storage 接口文档^69

69 https://developer.mozilla.org/en-US/docs/Web/API/Storage

logout 方法只是清除用户名值：

```
code/routes/routing/src/app/auth.service.ts

logout(): any {
  localStorage.removeItem('username');
}
```

最后两个方法：

- getUser 返回用户名或 null
- isLoggedIn 使用 getUser() 来返回 true，如果我们有用户

这些方法的代码如下：

```
code/routes/routing/src/app/auth.service.ts

getUser(): any {
  return localStorage.getItem('username');
}

isLoggedIn(): boolean {
  return this.getUser() !== null;
}
```

我们要做的最后一件事是导出 AUTH_PROVIDERS，以便它可以被注入到我们的应用中：

```
code/routes/routing/src/app/auth.service.ts

export const AUTH_PROVIDERS: Array<any> = [
  { provide: AuthService, useClass: AuthService }
];
```

现在我们有了 AuthService，可以将其注入到我们的组件中，以登录用户、检查当前登录用户、注销用户等。

稍后，我们还将在路由器中使用它来保护 ProtectedComponent。但首先，让我们创建我们用来登录的组件。

### LoginComponent

此组件将显示登录表单（在没有登录用户的情况下），或显示带有用户信息和注销链接的小横幅。

这里的相关代码是 `login` 和 `logout` 方法：

```
code/routes/routing/src/app/login/login.component.ts

export class LoginComponent {
  message: string;

  constructor(public authService: AuthService) {
    this.message = '';
  }

  login(username: string, password: string): boolean {
    this.message = '';
    if (!this.authService.login(username, password)) {
      this.message = 'Incorrect credentials.';
      setTimeout(function() {
        this.message = '';
      }.bind(this), 2500);
    }

    return false;
  }

  logout(): boolean {
    this.authService.logout();
    return false;
  }
}
```

一旦我们的服务验证了凭据，我们就登录用户。

组件模板有两个片段，根据用户是否登录来显示。

第一个是登录表单，受 *ngIf="!authService.getUser()" 保护：

```
code/routes/routing/src/app/login/login.component.html

</div>

<form class="form-inline" *ngIf="authService.getUser()">
  <div class="form-group">
    <label for="username">User: (type)</label>
    <input class="form-control" name="username" #username>
  </div>

  <div class="form-group">
    <label for="password">Password: (type)</label>
    <input class="form-control" type="password" name="password" #password>
  </div>

  <a class="btn btn-default" (click)="login(username.value, password.value)">
    Submit
  </a>
</form>
```

以及包含注销链接的信息横幅，受反向条件 *ngIf="authService.getUser()" 保护：

```
code/routes/routing/src/app/login/login.component.html

<div class="well" *ngIf="authService.getUser()">
  Logged in as <b>{{ authService.getUser() }}</b>
  <a href (click)="logout()">Log out</a>
</div>
```

当我们有身份验证错误时，还会显示另一段代码片段：

```
code/routes/routing/src/app/login/login.component.html

<div class="alert alert-danger" role="alert" *ngIf="message">
  {{ message }}
</div>
```

现在我们可以处理用户登录了，让我们创建一个将在用户登录后保护的资源。

