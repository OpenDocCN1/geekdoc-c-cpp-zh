

```javascript
// check if we have tweets to parse
if (data.length>0) {
  // variables for our notification
  var tIcon = "";
  var tTitle = "";
  var tBody = "";
  // loop through resultset in reverse
  for (var i=data.length-1; i>=0; i--) {
    // grab our profile image, screen name, and tweet
    tIcon = data[i].user.profile_image_url;
    tTitle = data[i].user.screen_name;
    tBody = data[i].text;
    // return the tweet info back to the main thread to display
    postMessage({msgType:"TWEET",icon:tIcon,title:tTitle,body:tBody});
    // store the id_str as the max id so we do not show again
    maxId = data[i].id_str;
  }
  // tell the main thread we are done this loop
  postMessage({msgType:'END',lastTweetId:maxId});
}
// Catch message from main thread
onmessage = function(event) {
  // grab our starting id of the last tweet
  var lastId = event.data;
  var qString = "";
  // check if our last id is a real tweet id
  if (lastId != 0) {
    // if a real tweet id then use the since_id
    qString = "?since_id="+lastId;
  } else {
    // no prior tweets read so grab a max of three
    qString = "?count=3";
  }
  // use importScripts as a JSONP method instead of inline script tags
  // currently following screen name BreakingNews but you can change
  // to whichever twitter user you would like to follow
  importScripts('http://api.twitter.com/1/statuses/user_timeline.json?screen_name=BreakingNews'+qString+'&callback=getResult');
}
```

在浏览器中加载主页面，在单击“设置权限”之前，单击“检查权限级别”按钮。这将调用 `checkPermissionLevel` 函数。该函数会先验证 `webkitNotifications` 是否可用，然后执行 `checkPermission` 方法以获取当前权限级别（整数值）。随后，该值会被转换为其含义，并以警报形式显示。这样，您可以快速验证是否已为显示桌面通知的域正确设置权限。您可以通过在浏览器设置中移除权限、拒绝权限，最后允许权限，来查看权限级别的变化。如果您尚未设置允许通知的权限，则在继续本示例之前，需要先完成此设置。

加载代码后，会将一个名为 `twitterWorker` 的全局引用设置到 Web Worker，并设置一个名为 `lastTweetId` 的全局变量，用于存储您为用户读取的最后一条推文的“书签”。加载时，此变量会被设置为零，以便您知道这是第一次加载页面，且未读取任何先前的推文。当您启动 Web Worker 来检索推文列表时，`lastTweetId` 会被传递给 Web Worker，用于确定要显示的推文。您需要在主页面中保留此变量，因为一旦 Web Worker 完成推文的检索和解析，Worker 就会终止。每次您请求推文时，都会创建一个新的 Web Worker。

要启动为用户检索推文并显示通知的过程，请单击“获取推文”按钮。这将执行 `grabTweets` 方法，该方法首先会在控制台日志中添加一条日志消息，以验证您正在启动检索过程。接下来，该函数会从 `twitter-worker.js` 文件创建一个新的 Web Worker。在深入此任务之前，让我们先看看 `grabTweets` 函数的其余部分做什么，因为按设计，Web Worker 在您通过消息指示其开始处理之前不会执行任何操作。`grabTweets` 函数的下一步是将 `onmessage` 事件处理程序分配给 Web Worker，以便当 Web Worker 发回消息时，您可以访问这些消息。您将使用与第 12 章“通信与线程”中 Web Worker 示例类似的消息通信风格，Web Worker 可以根据带有消息类型和与该消息类型关联的参数的 JSON 格式有效载荷，发回不同类型的消息。

Web Worker 会向主页面发送两种不同类型的消息：TWEET 消息和 END 消息。如果您收到 `msgType` 为 TWEET 的消息，这意味着 Web Worker 已找到要显示的推文，然后您将使用其余有效载荷来显示一条通知，其中包含用户图像的图标、作为标题的用户名，以及作为正文的推文。本示例中的代码会创建通知；添加 `ondisplay`、`onclose` 和 `onerror` 事件处理程序；最后显示通知。`onclose` 和 `onerror` 事件处理程序只会记录一条控制台日志消息，以显示何时捕获了事件。您将使用 `ondisplay` 处理程序在显示通知时播放声音，并设置一个超时，以便在用户未关闭通知的情况下自动将通知从桌面中移除。然后通过 `show` 方法显示通知。

END 消息会向主页面指示 Web Worker 已完成任何推文的检索和处理。通过让 Web Worker 告知您线程已结束，您可以确保不会同时运行多个 Worker（线程），并确保在一个 Worker 结束和启动新 Worker 之间等待给定的时间。END 消息将包含最后一条推文 ID，如果未检索到任何推文，则包含值零。如果需要，最后一条推文 ID 会更新最后一个书签，以跟踪最后检索的消息。设置最后一条推文 ID 后，然后会设置定时器以再次启动 `grabTweets` 函数。我们没有为本示例添加停止功能，但您可以轻松添加一个带有标志的功能，以防止未来的检索并在需要时取消当前的 Web Worker。在 `grabTweets` 函数的末尾，代码会通过发送一条消息将书签 `lastTweetId` 传递给 Web Worker，来指示 Web Worker 开始。

现在让我们深入 Web Worker，简要了解用户推文的检索过程。在 Web Worker 中，基本有两个部分：通过 `onmessage` 事件处理程序请求信息，以及在 `getResult` 函数中解析结果集。Web Worker 是通过带有最后一条推文 ID 的消息启动的，因此 Web Worker 的 `onmessage` 处理程序会获取最后一条推文 ID，并利用 Worker 的 `importScripts` 方法创建一个 URL REST 请求。就像使用内联脚本标签一样，`importScripts` 只是将外部脚本或一组脚本加载到 Web Worker 中。这将使您能够绕过跨域安全问题。在请求 URL 上，请确保使用 `callback` 查询字符串选项来命名 `getResult` 函数，以便在结果返回时启动该函数。此外，您会根据这是首次请求还是后续请求，动态设置一些参数。有关这些搜索选项的进一步说明，请参阅 Twitter API 文档。

一旦回调函数 `getResult` 使用 JSON 结果被调用，Web Worker 就会检查数据长度是否大于零，以确定是否有任何推文。如果长度大于零，因此有推文可供解析，脚本将遍历结果的每个子项，并提取图像 URL、用户名和推文。脚本获得这些字段后，Web Worker 会将包含通知信息的消息发回主线程。发送消息后，Web Worker 会将推文 ID 存储在一个变量中，以便在处理结束时发回主页面，作为下一组要开始的推文的书签。您可能会注意到，脚本按逆序解析推文结果集。原因是第一条记录是最新的，最后一条记录是最旧的。因为您希望按照推文编写的顺序显示通知，所以需要按逆序显示。本示例展示了如何显示通知、自动移除通知，并将其与其他 API 集成，以便在用户可能未查看页面事件的浏览器窗口时也能提醒用户。

