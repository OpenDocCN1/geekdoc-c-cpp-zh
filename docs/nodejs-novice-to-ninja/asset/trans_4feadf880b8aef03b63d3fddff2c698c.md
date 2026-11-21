

[ gameId ]);
return game?.[0];
}

假设游戏 ID 有效且游戏的 time_started 值为 NULL，
则代码会渲染位于 web/views/game.ejs 的模板。配置
变量会传递给模板中的客户端脚本：

```
<script type="module">
window.cfg = {
wsDomain: '<%= wsDomain %>',
gameId: '<%= game.id %>',
playerName: '<%= playerName %>'
};
</script>
<script type="module" src="/js/main.js"></script>
```

这会配置 web/static/js/main.js 中客户端脚本使用的值。

在必要时，会使用 web/views/error.ejs 模板显示错误：

- 无效的游戏 ID 会返回 HTTP 404 Not found 错误。
- 已开始的游戏（time_started 不为 NULL）会返回 HTTP 403 Forbidden 错误。

## 摘要

应用程序的 Express 部分说明了如何将 URL 路由解析为触发服务器端功能。

此时，所有加入游戏的玩家都已加载 web/views/game.ejs 模板。此后的所有测验游戏处理现在都使用客户端 JavaScript 和 WebSocket 服务器消息处理（参见第 16 章）。Express 已完成它的任务！

## 第 16 章：实时多人测验示例：WebSocket 代码

第 11 章介绍了 WebSocket，它在客户端浏览器和服务器之间建立双向交互通信通道。

我们的测验应用程序启动三个 WebSocket 服务器，可启动的服务器数量没有限制。但是：

- 用户会连接到单个服务器，并在整个会话期间保持连接。
- 同一游戏中的两个用户 *可能* 连接到不同的 WebSocket 服务器。

### 发起 WebSocket 连接

位于 web/static/js/main.js 的客户端 JavaScript 会发起到 WebSocket 服务器地址的连接，并在连接建立时发送 gameInit 消息。请注意，window.cfg.wsDomain、window.cfg.gameId 和 window.cfg.playerName 是 Express 传递给 web/views/game.ejs 模板的值：

```
// client-side code
// handle WebSocket communication
const ws = new WebSocket( window.cfg.wsDomain );
// connect to server and send game ID and initial player name
ws.addEventListener('open', () => {
sendMessage( 'gameInit', { gameId: window.cfg.gameId,
playerName: window.cfg.playerName } );
});

// send message
function sendMessage(type, data = null) {
  ws.send( `${ type }:${ JSON.stringify( data ) }` );
}
```

现在，事件处理函数可以接收来自 WebSocket 服务器的传入消息：

```
// receive message
ws.addEventListener('message', e => {
  // process...
});
```

位于 ws/index.js 的服务器端脚本会初始化一个 [ws 库] WebSocketServer 对象，并监听新的客户端连接和传入消息：

```
// server
ws = new WebSocketServer({ port: cfg.wsPort, perMessageDeflate: false });

// client connected
ws.on('connection', (socket, req) => {
  console.log(`connection from ${ req.socket.remoteAddress }`);

  // message received from client
  socket.on('message', async (msg) => {
    // process...
  });
}
```

### WebSocket 消息格式

测验应用程序对客户端或服务器发送的所有 WebSocket 消息都使用相同的格式。标识类型的字符串后跟一个冒号字符和 JSON 格式的负载数据：

```
messageType: { jsondata }
```

例如，上面所示的 gameInit 消息会在发起 WebSocket 连接后不久，将游戏 ID 和玩家名称传递给服务器：

```
gameInit: { "gameId": "a23", "playerName": "Craig" }
```

当接收到来自玩家的消息时，WebSocket 服务器可能会立即执行某些操作。但是，大多数消息会转发到所有用户连接到同一游戏的 WebSocket 服务器。然后，每个 WebSocket 服务器（包括最初接收消息的服务器）都会处理该消息，并在大多数情况下将其传回其连接的客户端，在客户端上发生 DOM 和游戏状态更新。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_282_0.png)

### PostgreSQL 发布-订阅

消息使用 PostgreSQL 的 pub–sub 功能广播到所有 WebSocket 服务器。pubsub 表包含以下字段：

- id: 自增整数
- game_id: 游戏 ID 整数（未编码）（game.id 的外键）
- type: 消息类型
- data: 采用快速 JSONB 二进制格式的消息负载
- queued: 当前时间戳

当单个 WebSocket 服务器想要共享事件时，它会使用 libshared/quizdb.js 中的 broadcast() 函数向 pubsub 表插入一条新记录：

```
// broadcast an event
export async function broadcast( game_id, type, data ) {
    return await dbInsert({
        table: 'pubsub',
        values: { game_id, type, data },
        return: 'id'
    });
}
```

名为 pubsub_insert_trigger 的数据库触发器会在向 pubsub 表插入记录时调用 sub_insert_notify() 函数。这会执行 PostgreSQL pg_notify() 命令，将记录发送给所有订阅者：

```
CREATE OR REPLACE FUNCTION pubsub_insert_notify()
RETURNS trigger AS
$BODY$
BEGIN
    PERFORM pg_notify('pubsub_insert', row_to_json(NEW)::text);
    RETURN NULL;
END;
$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
CREATE TRIGGER "pubsub_insert_trigger"
AFTER INSERT ON public.pubsub FOR EACH ROW
EXECUTE FUNCTION pubsub_insert_notify();
```

在 libshared/quizdb.js 中定义了一个扩展 Node.js EventEmitter 类的 PubSub 对象：

```
// pubsub event emitter
class PubSub extends EventEmitter {
  constructor(delay) {
    super();
  }

  async listen() {
    if (this.listening === true) {
    this.listening = true;

    const client = await pool.connect();

    client.on('notification', event => {
      try {
        const payload = JSON.parse( event.payload );
        if ( payload ) {

          this.emit(
            `event:${ payload.game_id }`,
            {
              gameId: payload.game_id,
              type: payload.type,
              data: payload.data
            }
          );
        }
      }
      catch (e) {
      }
    });

    client.query('LISTEN pubsub_insert;');
  }
}
```

会实例化并导出一个名为 pubsub 的单个对象实例。会调用 listen() 方法，该方法连接到数据库，并在发生通知事件时定义处理函数。这会发出一个名为 event:<gameId> 的 Node.js 事件，其负载对象包含 gameId、type 字符串和 JSON 解析后的 data 对象：

```
export const pubsub = new PubSub();
await pubsub.listen();
```

然后，每个服务器上的游戏实例会使用 pubsub.on 方法订阅 event:<gameId> 事件：

```
import * as db from '../libshared/quizdb.js';

// abbreviated code
class Game {
  #handlerFunction = async e => await this.#eventHandler(e);

  // initialize game
  async create( gameId ) {
    this.gameId = gameId;

    // monitor incoming events
    this.db.pubsub.on(`event:${ this.gameId }`,
    this.#handlerFunction);
  }
}
```

当发生事件时，会调用私有 #eventHandler() 函数。它接收传入数据并可以相应地做出反应：

```
// incoming event sent to all game servers
async #eventHandler({ gameId, type, data }) {
  console.log('Shared server event', type, data);
  // ...
  // handle server event (on all servers)
  switch (type) {
    //...
  }
}
```

### 游戏逻辑

本节概述了游戏逻辑，涵盖从加入、开始、游玩到完成测验的过程。请注意以下几点：

- 位于 web/static/js/main.js 的客户端 JavaScript 会在发生事件时（例如回答问题）将消息从客户端发送到 WebSocket 服务器。
- 位于 ws/index.js 的 WebSocket 服务器端 JavaScript 会接收来自客户端的消息并执行相应功能。在大多数情况下，消息会广播到运行同一游戏的所有 WebSocket 服务器。它们接收数据并将其传回该游戏上的所有连接客户端。
- 位于 web/static/js/main.js 的客户端 JavaScript 会接收传入消息并相应地更新 DOM 或游戏状态。

HTML <body> 类会设置为传入消息类型。这可以根据游戏状态触发 CSS 显示或隐藏特定元素。

在某些情况下，客户端上发生的操作在被传输到所有 WebSocket 服务器及其连接的客户端，并从服务器接收回来之前，都不会产生任何效果！

### 加入游戏

当玩家访问 URL /game/<gameCode>/<playerName>（例如 /game/a23/Craig）上的有效游戏时，客户端会与单个服务器建立 WebSocket 连接并发送 gameInit 消息。例如：

```
gameInit:{"gameId": "a23", "playerName": "Craig" }
```

这会触发 WebSocket 服务器上的消息事件处理函数，从而启动游戏（if 块）：

