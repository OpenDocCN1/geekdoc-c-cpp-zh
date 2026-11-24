

在 Python 代码中，你需要导入两个模块，它们都随 Anaconda 一起提供，所以你应该已经安装了它们。其中一个是来自 urllib（URL Library 的缩写）的 `request` 模块，它允许你向 Web 发送请求以获取资源，并读取 Web 返回的内容。第二个名为 BeautifulSoup，源自《爱丽丝梦游仙境》一书中的一首歌。它提供了解析你已检索的网页中你感兴趣的特定数据项的工具。所以要开始，请打开 Jupyter 笔记本或在 VS Code 中创建一个 .py 文件，并按如下方式输入前两行：

```python
# Get request module from url library.
from urllib import request
# This one has handy tools for scraping a web page.
from bs4 import BeautifulSoup
```

接下来，你需要告诉 Python 感兴趣的页面位于互联网的哪个位置。在此示例中，URL 是

```
https://alansimpson.me/python/scrape_sample.html
```

你可以通过将 URL 输入浏览器的地址栏并按 Enter 来验证这一点。但要抓取页面，你需要将该 URL 放入 Python 代码中。你可以给它一个简短的名称，例如 page_url，方法是将其赋值给一个变量，如下所示：

```python
# Sample page for practice.
page_url = 'https://alansimpson.me/python/scrape_sample.html'
```

要将该位置的网页加载到你的 Python 应用中，请创建另一个变量，我们将其命名为 rawpage，并使用 request 模块的 urlopen 方法来读取页面。代码如下所示：

```python
# Open that page.
rawpage = request.urlopen(page_url)
```

为了在后续代码中相对容易地解析该页面，请将其复制到一个 BeautifulSoup 对象中。我们将在代码中将该对象命名为 soup。你还需要告诉 BeautifulSoup 你希望如何解析页面。你可以使用 html5lib，它也随 Anaconda 一起提供。所以只需添加这些行：

```python
# Make a BeautifulSoup object from the html page.
soup = BeautifulSoup(rawpage, 'html5lib')
```

## 解析页面的一部分

大多数网页都包含大量用于页眉、页脚、侧边栏、广告以及页面中其他内容的代码。主内容通常只位于一个部分中。如果你能识别出该部分，你的解析代码将运行得更快。在本示例中，我们自己创建了网页，并将所有主内容放在一对 <article> ... </article> 标签之间。在以下代码中，我们将该代码块赋值给名为 content 的变量。页面中的后续代码将只解析页面的这一部分，这有助于提高速度和准确性。

```python
# Isolate the main content block.
content = soup.article
```

### 存储解析的内容

抓取网页时，你的目标通常是只收集感兴趣的特定数据。在此示例中，我们只想要若干链接的 URL、图片源和文本。我们知道会有多行数据。一种简单的存储方法是将它们放入列表中。在此代码中，我们为此目的创建一个名为 links_list 的空列表，代码如下：

```python
# Create an empty list for dictionary items.
links_list = []
```

接下来，代码需要遍历页面内容中的每个链接标签。每个链接都以 <a> 标签开始和结束。要告诉 Python 逐个遍历每个链接，请在循环中使用 BeautifulSoup 的 find_all 方法。在以下代码中，遍历链接时，我们将当前链接赋值给名为 link 的变量：

```python
# Loop through all the links in the article.
for link in content.find_all('a'):
```

每个链接的代码大致如下所示，尽管每个链接都有唯一的 URL、图片源和文本：

```html
<a href="https://alansimpson.me/datascience/python/lists/"
    img src=".../datascience/python/lists/lists256.jpg" alt="Python lists">
    <span>lists</span>
</a>
```

我们想要的三个数据项是：

- 链接 URL，即 <a> 标签中 href= 后面括号内的内容。
- 图片源，即 img 标签中 src= 后面括号内的内容。
- 链接文本，即 <span> ... </span> 标签内的文本。

以下代码通过在 BeautifulSoup 上使用 .get() 方法来提取每个组件，以隔离链接内部的内容（即每个链接开始和结束的 <a> 和 </a> 标签之间的内容）。要获取链接的 URL 部分并将其放入名为 url 的变量中，我们使用以下代码：

```python
url = link.get('href')
```

你需要确保将其缩进在循环下方，以便对每个链接执行。
要获取图片源并将其放入名为 img 的变量中，我们使用以下代码：

```python
img = link.img.get('src')
```

文本位于链接底部附近的 <span> ... </span> 标签之间。要获取该文本并将其放入名为 text 的变量中，请添加以下代码行：

```python
text = link.span.text
```

对于该操作，你不需要使用 .get()，因为文本不在像 href= 或 src= 这样的 HTML 属性中。它只是 <span> ... </span> 标签之间的文本。

最后，在进入页面中的下一个链接之前，你需要保存所有这些内容。一种简单的方法是使用以下代码将所有三个数据项追加到 links_list：

```python
links_list.append({'url': url, 'img': img, 'text': text})
```

这就是在每次循环中存储单个链接所有数据的全部内容。
不过还有一点需要注意。Web 浏览器对 HTML 代码中的错误非常宽容。因此，这里那里可能存在拼写错误或缺失的代码，这可能导致循环失败。通常这表现为属性错误，即 Python 找不到某个属性。如果数据缺失，我们希望 Python 只是跳过错误的行并继续运行，而不是崩溃并导致我们一无所获。因此，我们应该将获取各部分的整个操作放在 try: 块中，如果失败，它允许 Python 只跳过该链接并继续处理下一个。代码如下所示：

```python
# Try to get the href, image url, and text.
try:
    url = link.get('href')
    img = link.img.get('src')
    text = link.span.text
    links_list.append({'url' : url, 'img' : img, 'text' : text})
# If the row is missing anything...
except AttributeError:
    pass # skip it, don't blow up.
```

图 3-7 显示了目前的所有代码。如果你这样运行，你最终会得到一个填充了所有抓取数据的 links_list。但这对你帮助不大。很可能，你希望将其保存为数据以便在其他地方使用。你可以通过将数据保存到 JSON 文件、CSV 文件或两者都保存来实现这一点，具体取决于哪种对你最方便。在接下来的章节中，我们将向你展示如何同时完成这两项操作。

![](img/dcee1ad8be3cf272156328b546ca6285_352_0.png)

## 将抓取的数据保存到 JSON 文件

要将抓取的数据保存到 JSON 文件，首先在代码顶部附近导入 json 模块，如下所示：

```python
# If you want to dump data to json file.
import json
```

然后，在循环下方（不缩进，因为你不希望在每次循环中重复该代码），首先使用以下代码打开一个文件以供写入。你可以随意命名文件。我们选择将其命名为 links.json，如以下代码所示：

```python
with open('links.json', 'w', encoding='utf-8') as links_file:
```

最后，在该行下方缩进，使用 json.dump() 将 links_list 的内容转储到该 JSON 文件中。我们通常添加 ensure_ascii=False 以保留任何外国字符，但这完全是可选的：

```python
json.dump(links_list, links_file, ensure_ascii=False)
```

就这样！运行代码后，你将得到一个名为 links.json 的文件，其中包含 JSON 格式的所有抓取数据。如果你从 VS Code 打开它，它看起来会是一行很长的内容，因为我们没有添加任何换行符或缩进空格。但是，当你看到它是一行很长的内容时，你可以将整个内容复制/粘贴到像 jsonformatter.org 这样的网站，该网站将以更易读的格式显示数据，而不会更改文件的内容，如图 3-8 所示。

![](img/dcee1ad8be3cf272156328b546ca6285_353_0.png)

图 3-8：JSON 文件中的 Web 抓取数据。

## 将抓取的数据保存到 CSV 文件

如果出于任何原因，你希望直接将抓取的数据保存到 CSV 文件，请首先在代码顶部附近导入 csv 模块，如下所示：

```python
import csv
```

