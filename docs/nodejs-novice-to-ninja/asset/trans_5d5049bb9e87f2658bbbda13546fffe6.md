

![](img/d4731c5479f6bfd1ada49d65047b9e4c_323_0.png)

## 因此：

- 可以保留状态。如果需要，服务器应用程序可以为每个登录用户存储一个JavaScript对象。（我建议你编写无状态应用，但这并非强制要求！）
- 更改.js文件对正在运行的应用程序没有影响。只有在node进程停止并重新启动后，才会加载。
- 如果应用程序的任何部分导致崩溃，它将永久对所有人不可用！没有用户能够访问系统的任何部分，并且将丢失内存中保留的任何状态。

与PHP相比，Node.js模型有其优势和劣势，但将应用程序部署到生产服务器更具挑战性。

大多数廉价共享服务器主机支持PHP，因为可以通过将.php文件上传到服务器目录来运行它。提供Node.js的要少得多，因为你需要操作系统级访问权限来启动应用程序，而该应用程序在持续运行时可能会占用资源。

有些通过cPanel等系统提供Node.js功能，你可以在其中定义应用程序的启动命令和配置。然而，这些通常会施加诸如CPU限制或无法访问npm等限制。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_324_0.png)

## Node.js应用程序准备

你的开发环境和部署环境将有所不同。作为最低要求，生产服务器应将NODE_ENV环境变量设置为production：

```
NODE_ENV=production
```

设置后，Express框架将禁用详细日志并启用模板缓存以提高性能。其他模块可能提供类似的优化，但请检查其README文件和文档。

在内部，你的应用程序可以检测NODE_ENV的值并禁用终端调试消息，或进行诸如记录到文件等其他更改。例如：

```
// running in development mode?
const DEVMODE = (process.env.NODE_ENV !== 'production');
if (DEVMODE) {
  console.log('application started in development mode');
} else {
  writeToLog('application started in production mode');
}
```

可能需要其他环境变量来定义应用程序配置或数据库连接。

最后，生产服务器通常应使用node运行时命令而不是nodemon或类似工具来启动应用程序。不应使用--inspect和--enable-source-maps等命令行选项。

## 专用服务器托管

在Node.js的早期，除了启动真实或虚拟Linux服务器之外几乎别无选择。它可能仍然是应用程序部署最常用的方法，并需要DevOps人员：

1. 配备适当的CPU、RAM和磁盘空间
2. 安装适当版本的Node.js运行时
3. 从存储库拉取应用程序
4. 使用npm安装所有项目和全局依赖项
5. 使用node app.js启动应用程序（视情况而定）

每次更新都会重复执行步骤3至5，尽管持续集成和/或持续部署解决方案可以自动化该过程。

许多主机提供虚拟服务器，包括[DigitalOcean Droplets]()、[Amazon EC2]()、[Google Compute Engine]()和[Azure虚拟机]()。

> **sudo不推荐**
>
> 避免使用sudo以管理员权限运行你的Node.js应用程序。该应用程序或其任何模块将拥有执行任何操作的权限——例如擦除操作系统文件。

## HTTP和HTTPS注意事项

第5章展示了如何在Express中配置SSL证书。这不建议在生产服务器上使用，因为应用程序必须使用sudo启动才能允许使用低于1000的HTTP端口（HTTP的80端口或HTTPS的443端口）。

更好的选择是在非标准端口（例如3000）上启动应用程序，然后使用反向代理（参见下面的“使用反向代理”部分）来转发传入流量。

本书中的示例在不安全的HTTP连接上启动开发服务器。这对于测试没问题，但在前端和后端代码中引用内部URL时必须小心。

一些开发人员为其开发服务器创建伪自签名证书，这使得引入不一致的HTTP/HTTPS URL变得更加困难。浏览器会抛出“证书无效”错误，但你可以选择忽略它。我不推荐这种做法：它过去曾让我吃过苦头！当浏览器遇到伪证书时，其行为通常会有所不同。例如，它们会禁用缓存，这可能导致生产服务器上出现奇怪的错误。

我建议你采取以下任一方法：

- 开发期间使用HTTP，但在引用可能在生产服务器上为HTTPS的内部URL时要小心。
- 使用mkcert生成真实且受本地信任的SSL证书。这些证书可以在你自己的开发电脑上使用，但你无法与其他团队成员共享（因此他们需要生成自己的证书）。

## 进程管理

Node.js应用程序在单个处理线程上运行。换句话说，你64核服务器CPU中的63个核心处于空闲状态。

你可以实现自己的集群代码在所有可用CPU核心上运行应用程序，但这可能比较困难（参见第12章以及Node.js文档）。更好的解决方案是使用进程管理器，它通过以下方式使你的生产应用程序更高效：

- 在不同CPU核心上运行多个实例
- 在实例崩溃时重启它

要使此方法有效，你的应用程序必须是无状态的。避免在变量或本地文件中存储可能在不同实例之间有所不同的应用程序或用户状态。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_327_0.png)

PM2是Node.js进程管理的主要竞争者。全局安装后，你可以在所有可用CPU核心上以集群模式启动Node.js应用程序：

```
pm2 start app.js -i max
```

### PM2端口冲突

PM2会神奇地管理端口。如果你的Express应用程序的十六个实例都在监听端口3000，PM2将确保它们不会冲突。发送到端口3000的单个请求会被转发到一个应用程序实例。下一个请求可能会转发到另一个实例。

请注意，如果使用npm脚本启动应用程序，PM2端口管理可能会失败。

可以使用pm2 status监控运行中的进程。

## 使用反向代理

反向代理将传入请求转发到你的Node.js Web应用程序。大多数Web服务器都可以配置为反向代理——包括NGINX。

这有几个优势：

- 可以在同一服务器上配置任意数量的域名和应用程序。
- 你的Node.js应用程序可以集群化并在不使用sudo的情况下启动。
- HTTPS的SSL证书可以由Web服务器管理。
- Web服务器可以配置为提供静态资源——例如客户端图像、CSS和JavaScript。这比将请求传递给Express更高效，因为大多数Web服务器都是多线程的。

位于/etc/nginx/sites-available/default的NGINX配置文件可以定义传入端口、设置SSL证书、查找静态文件，并在找不到静态文件时将请求解析到Node.js应用程序：

```
server {
    listen 80;
    listen 443 ssl;

    # live domain
    server_name myapp.com;

    # HTTPS certificates
    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # static file?
    location / {
        root /home/node/myapp/static/;
        index index.html;
        try_files $uri $uri/ @nodejs;
    }

    # Node.js reverse proxy
    location @nodejs {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

NGINXConfig配置工具可以帮助创建适合你需求的设置。

## 静态网站托管（Jamstack）

如果你的应用程序主要使用客户端HTML、CSS和JavaScript，那么部署Node.js应用程序或使用任何服务器端运行时可能不是必需的。静态网站生成器（SSG）使用内容（通常是Markdown格式）和模板构建基于目录的HTML文件。有许多SSG，但Eleventy是更流行的Node.js选项之一。

生成的构建文件可以上传到任何Web服务器。这些页面提供：

