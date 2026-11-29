

return;
}

// Create the XML parser
XMLParser *parser = [[XMLParser alloc] init];

// Parse the XML from the data object
root = [parser parseXMLFromData:data];

// Store off the top level parent of forecasts
forecastsRoot = [root nodesForKey:@"forecast*"][0];

[self.tableView reloadData];
// Start the data task
[dataTask resume];
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    TreeNode *forecastRoot = forecastsRoot.children[indexPath.row];
    NSString *day = [forecastRoot attributes][@"day"];
    TreeNode *cloudsNode = [forecastRoot nodeForKey:@"clouds*"];
    NSString *wxDescription = [cloudsNode attributes][@"value"];

    UITableViewCell *cell =
    [self.tableView dequeueReusableCellWithIdentifier:@"cell"];
    if (cell == nil)
    {
        cell = [[UITableViewCell alloc]
        initWithStyle:UITableViewCellStyleSubtitle
        reuseIdentifier:@"cell"];
    }
    cell.textLabel.text = wxDescription;
    cell.detailTextLabel.text = day;
    return cell;
}

## 树

使用树形数据结构是表示 XML 数据的一种绝佳方式。它们允许你创建穿过数据的搜索路径，从而让你能找到自己正寻找的数据，只要你能把数据舒适地放进内存中。你可以检索所有元素、查找某个成功值，等等。树会把基于文本的 XML 重新转换回多维结构。

为了弥合 NSXMLParser 与基于树的解析结果之间的鸿沟，你可以使用一个基于 NSXMLParser 的辅助类来返回更标准的、基于树的数据。这需要一棵简单的树节点，就像这里展示的这样：

```
@interface TreeNode : NSObject
@property (nonatomic, weak)    TreeNode   *parent;
@property (nonatomic, strong)  NSMutableArray *children;
@property (nonatomic, strong)  NSString    *key;
@property (nonatomic, strong)  NSDictionary *attributes;
@property (nonatomic, strong)  NSString    *leafValue;
@end
```

这个节点使用双向链接来访问其父节点和子节点，从而允许在树中进行双向遍历。只有从父到子的值会被保留，这使得树可以在不被显式拆除的情况下释放。

例如，下面这段来自开放的 http://weathermap.org Web 服务的简化 XML 片段：

```
<time days="2013-12-01">
    <clouds value="sky is clear"/>
</time>
```

这段有效的 XML 会被解析成两个 TreeNode 对象，其键值分别为 time 和 clouds。time 节点的 children 数组将包含一个 clouds 节点。clouds 节点将以一个 time 节点作为父节点。time 节点将拥有一个 attributes 字典，其中包含一个键为 day、值为 2013-12-01 的项。同样，clouds 节点将拥有一个 attributes 字典，其中包含一个 value 键以及对应的值 sky is clear。

## 构建解析树

配方 13-6 介绍了 XMLParser 类。它的职责是在 NSXMLParser 类遍历 XML 源的过程中构建一棵解析树。三个标准的 NSXML 例程（开始元素、结束元素和发现字符）读取 XML 流，并在树中执行递归的深度优先下降。

这个类在遇到新元素时（parser:didStartElement:qualifiedName:attributes:）添加新节点，在遇到文本时（parser:foundCharacters:）添加叶值。由于 XML 允许在同一树深度上存在兄弟节点，这段代码使用一个栈来跟踪通往树根当前路径。兄弟节点总是在 parser:didEndElement: 中弹回到同一个父节点，因此它们会被添加到正确的层级上。

在完成 XML 扫描之后，parseXMLFromData: 方法返回根节点。

## 配方 13-6 XMLParser 辅助类

```
// Implementation XMLParser
// Parser returns the tree root. Go down
// one node to the real results
// (TreeNode *)parse: (NSXMLParser *)parser
{
    stack = [NSMutableArray array];
    TreeNode *root = [TreeNode treeNode];
    [stack addObject:root];

    [parser setDelegate:self];
    [parser parse];

    // Pop down to real root
    TreeNode *realRoot = [[root children] lastObject];

    // Remove any connections
    root.children = nil;
    root.leafValue = nil;
    root.key = nil;
    realRoot.parent = nil;

    // Return the true root
    return realRoot;
}
```

```
- (TreeNode *)parseXMLFromURL:(NSURL *)url
{
    TreeNode *results = nil;
    @autoreleasepool {
        NSXMLParser *parser =
            [[NSXMLParser alloc] initWithContentsOfURL:url];
        results = [self parse:parser];
    }

    return results;
}
```

```
- (TreeNode *)parseXMLFromData:(NSData *)data
{
    TreeNode *results = nil;
    @autoreleasepool {
        NSXMLParser *parser =
            [[NSXMLParser alloc] initWithData:data];
        results = [self parse:parser];
    }

    return results;
}
```

```
}
// Descend to a new element
- (void)parser: (NSXMLParser *)parser
    didStartElement: (NSString *)elementName
    namespaceURI: (NSString *)namespaceURI
    qualifiedName: (NSString *)qName
    attributes: (NSDictionary *)attributeDict
{
    if (qName) elementName = qName;

    TreeNode *leaf = [TreeNode newNode];
    leaf.parent = [stack lastObject];
    [(NSMutableArray *)[[stack lastObject] children] addObject:leaf];
    leaf.attributes = attributeDict;
    leaf.key = [NSString stringWithString:elementName];
    leaf.leafValue = nil;
    leaf.children = [NSMutableArray array];

    [stack addObject:leaf];
}
```

```
// Pop after finishing element
- (void)parser: (NSXMLParser *)parser
    didEndElement: (NSString *)elementName
    namespaceURI: (NSString *)namespaceURI
    qualifiedName: (NSString *)qName
{
    [stack removeLastObject];
}
```

```
// Reached a leaf
- (void)parser: (NSXMLParser *)parser
    foundCharacters: (NSString *)string
{
    if (![[stack lastObject] leafValue])
    {
        [[stack lastObject]
            setLeafValue: [NSString stringWithString:string]];
        return;
    }
    [[stack lastObject] setLeafValue:
        [NSString stringWithFormat:@"%@%@",
            [[stack lastObject] leafValue], string]];
}
@end
```

## 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 13 章对应的文件夹。

## 总结

本章介绍了基本的网络支持技术。你已经看到了如何检查网络连通性、下载数据，以及与 JSON 之间进行相互转换。这里有几条可以带走的思考：

-   苹果公司的网络支持有一部分是通过底层的基于 C 的例程提供的。如果你能找到友好的 Objective-C 封装来简化你的编程工作，不妨考虑使用它。唯一的缺点出现在你专门需要在应用程序最基础的层面进行紧密的网络控制时，而这种情况很罕见。外面有非常出色的资源。只需在网上搜索它们即可。

-   iOS 7 中基于 NSURLSession 的 URL 加载系统为从互联网下载和上传数据提供了一种强大的新抽象。尽可能利用这个新 API。

-   iOS 7 中的后台传输支持在提供响应迅速且保持最新的用户体验方面极为有用。当它与 iOS 7 中同时引入的新静默推送通知（不显示提醒但可以触发下载活动的通知）以及后台获取（一种用于频繁后台下载的新后台模式）结合起来时，你的应用程序在用户启动时就能始终是最新的。

-   关于从设备连接到网络，最重要的一课是：它可能会失败。请据此设计你的应用程序。检查网络连通性，测试被中止的下载，并假定数据到达时可能已损坏。其他一切都源自这个基本事实：你不能指望数据在你想要的时候、以你预期的方式、按你请求的样子到达。

-   在处理网络时，永远要想着“多线程”。在网络以及主线程方面 approach 上的天真做法很可能导致你的应用程序被直接终止。在联网应用中创造积极的用户体验时，块（block）和队列是你新的最佳伙伴。

