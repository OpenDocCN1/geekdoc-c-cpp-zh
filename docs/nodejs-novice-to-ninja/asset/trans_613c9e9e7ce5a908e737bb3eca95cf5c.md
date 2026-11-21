

当数据更加有机且关系较为松散时，NoSQL 数据库非常实用。考虑一个存储个人联系人电话号码的地址簿：

- 你可以在 SQL 数据库中分配一个电话字段，但这过于限制：联系人可能有家庭、工作和手机号码。为某些联系人分配三个电话字段会很浪费，但对另一些联系人来说又不够。单独的电话表是最灵活的选项，但这会增加复杂性。

- 在 NoSQL 数据库中，电话号码可以定义为与联系人关联的无限对象数组。例如：

```
{
  "firstName": "Contact",
  "lastName": "One",
  "telephone": [
    { "home": "1-01234567890" },
    { "work": "2-01234567890" },
    { "iPhone": "3-01234567890" },
    { "Android phone": "4-01234567890" },
    { "Test phone": "5-01234567890" }
  ]
}
```

## 启动 MongoDB 应用程序

要使用基于 MongoDB 的应用程序，请导航到 pagehit-mongodb 目录，并使用 docker-compose up 启动 MongoDB 和 Adminer 客户端。

### 使用自己的 MongoDB 安装？

数据库配置参数在项目的 .env 文件中定义。它配置 Docker，Node.js 应用程序使用 dotenv 模块读取它。

如果你使用自己的 MongoDB 安装，请编辑 .env 文件并相应更改配置参数。在大多数情况下，只需更改 root 用户的密码（MONGO_INITDB_ROOT_PASSWORD）。

在另一个终端中，安装 package.json 中引用的 Node.js express、mongodb 和 dotenv 依赖项：

```
npm install
```

然后启动页面命中应用程序：

```
npm start
```

最后，在另一个终端中启动 Web 服务器，以便你可以加载测试页面：

```
npx small-static-server 8888 ./test
```

你现在有四个服务在运行：

- • MongoDB 数据库位于 http://localhost:27017
- • Adminer 数据库客户端位于 http://localhost:8080/
- • 页面命中服务位于 http://localhost:8001/
- • 测试页面 Web 服务器位于 http://localhost:8888/

如果端口冲突，可以在 .env 文件中定义不同的端口。

访问 http://localhost:8888/page1.html 或 http://localhost:8888/page2.html 查看页面计数器。刷新并观察计数器增加。

你可以使用 http://localhost:8080/ 上的 Adminer 面板查看数据库数据。使用 .env 中指定的凭据登录：

- • 系统：MongoDB
- • 服务器：host.docker.internal（如果不使用 Docker Desktop，则为你的网络 IP 地址）
- • 用户名：root
- • 密码：rootuserpw
- • 数据库：pagehitmongo

语言：英语

Adminer 4.8.1

## 登录

| 系统 | MongoDB (alpha) |
| --- | --- |
| 服务器 | host.docker.internal |
| 用户名 | root |
| 密码 | ****** |
| 数据库 | pagehitmongo |

登录 ☐ 永久登录

点击 hit 集合，然后点击 **选择数据**。

## 选择：hit

MongoDB (alpha) » host.docker.internal » pagehitmongo » 选择：hit

Adminer 4.8.1

数据库：pagehitmongo

hit

选择数据   显示结构   新建项目

选择   搜索   排序   限制 50   文本长度 100   操作 选择

| 修改 | _id | hash |
| --- | --- | --- |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205195aa6cf40f48e066c") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205495aa6cf40f48e0667") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205495aa6cf40f48e0668") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205595aa6cf40f48e0669") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c206195aa6cf40f48e066a") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c206195aa6cf40f48e066b") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c206195aa6cf40f48e066c") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061a95aa6cf40f48e066d") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e066e") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e066f") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e0670") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e0671") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e0672") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c21b9a496fa09d4678765") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c21b9a496fa09d4678767") | 950d58bcc99693b6d4db380477684 |

全部结果 - 16 行   修改   已选 (0)   导出 (16)
保存   编辑   克隆   删除

导入

观看本章视频，查看代码实际运行效果。

## MongoDB 功能

lib/pagehit.js 文件处理所有 MongoDB 功能。它加载所需模块，并使用 dotenv 模块从 .env 文件中提取配置参数：

```
import dotenv from 'dotenv';
import { MongoClient } from 'mongodb';
import httpReferrer from './httpreferrer.js';

// load .env configuration
dotenv.config();
```

你需要一个 Node.js 包来与数据库通信。这些通常被称为数据库 **客户端、连接器或驱动程序**，这里使用的是 MongoDB 原生驱动程序。它提供用于构建和执行任何 MongoDB 命令的低级方法。

将连接字符串传递给 MongoClient 驱动程序构造函数，它设置数据库用户的名称、密码、主机和端口。调用异步 .connect() 方法来建立连接：

```
// connect to MongoDB
const client = new MongoClient(
  `mongodb://${process.env.MONGO_INITDB_ROOT_USERNAME}:${
    process.env.INITDB_ROOT_PASSWORD
  }@${process.env.MONGO_INITDB_HOST}:${
    process.env.MONGO_INITDB_PORT
  }/`,
  { useNewUrlParser: true, useUnifiedTopology: true }
);

await client.connect();
```

然后代码连接到特定数据库（pagehitmongo）并引用 hit 集合以供后续使用（**集合**是一组类似 JSON 的文档）：

```
const db = client.db(process.env.MONGO_INITDB_DATABASE),
hit = db.collection('hit');
```

MongoDB 允许你在不预先描述数据的情况下，将数据任意添加到集合中的文档（虽然可以定义架构以便从数据验证中受益）。但是，你应该为经常查询的值建立索引，以使搜索更快、更高效。

## 什么是数据库索引？

索引是按特定顺序排列的一个或多个字段中数据的列表——很像书中的索引。例如，每个人注册时可能会创建许多用户记录。当有人登录时，你必须通过其电子邮件地址定位用户记录：

- 没有索引，数据库必须逐个搜索每个用户记录，直到找到正确的电子邮件。
- 在电子邮件字段上按升序字母顺序建立索引，数据库可以快得多地定位匹配记录。

索引应用于经常查询的字段。很想在每个字段上创建索引，但添加得越多，写入新记录和更新所有索引所需的时间就越长。

hit 集合在 URL 哈希和时间上创建了索引。每次启动应用程序时都会运行，但在首次尝试后会被忽略：

```
// add collection index
await hit.createIndex({ hash: 1, time: 1 });
```

lib/pagehit.js 导出一个默认异步函数。它从引用页面的 URL 生成哈希，但当未找到引用来源时返回 null：

```
// count handler
export default async function(req) {
	// hash of referring URL
	const hash = httpReferrer(req);

// no referrer?
if (!hash) return null;
```

然后确定浏览器的 IP 地址 (ip)、用户代理 (ua) 和访问时间 (time)：

```
// fetch browser IP address and user agent
const ipRe = req.ip.match(/(?:\d{1,3}\.){3}\d{1,3}/),
ip = ipRe?.[0] || null,
ua = req.get('User-Agent') || null,
time = new Date();
```

此数据使用 `insertOne()` 方法作为新文档添加到 hit 集合中。默认情况下，所有 MongoDB 文档也会向每个文档添加唯一的 `_id`：

```
try {
// store page hit
await hit.insertOne({ hash, ip, ua, time });
```

然后返回具有相同哈希的所有文档的计数：

```
// fetch page hit count
return await hit.countDocuments({ hash });
```

如果任何数据库操作失败，将抛出错误：

```
}
catch (err) {
throw new Error('DB error', { cause: err });
}
}
```

主 index.js 脚本加载此模块：

```
import pagehit from './lib/pagehit.js';
```

它在中间件函数中使用它，该函数将 `req.count` 设置为返回的页面计数。这可供后续 (`next()`) 中间件函数使用，但任何错误都会立即终止请求：

