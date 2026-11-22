

- 如果调试是一个问题，请使用 PyTorch，因为可以使用标准 Python 调试器（不过使用 Keras 时，由于界面简单，很少需要调试）。
- 如果需要多后端支持，请选择 Keras 或 TensorFlow。
- Keras 和 TensorFlow 提供更多部署选项，并简化将模型导出到 Web 的流程；使用 PyTorch 时，必须使用 Flask 或 Django 作为后端服务器。
- 为了快速原型开发，请使用 Keras，其次是 PyTorch。
- 如果可视化是优先事项，请选择 Keras 或 TensorFlow。
- 如果您已经在使用 Keras 或 TensorFlow，请对深度神经网络使用 Keras，对机器学习应用使用 TensorFlow。

## 计算机视觉库

计算机视觉是人工智能的一个分支，专注于训练计算机以与人类视觉非常相似的方式来看和处理数字图像和视频。目标是让计算机从图像中获得对世界状态的高层次理解，并返回适当的输出。例如，自动驾驶汽车应该检测到您何时偏离车道，并向您发出警告或自动将汽车转回车道。这需要在图像中检测、跟踪和分类特征。除了自动驾驶汽车之外，常见的应用还包括人脸检测与识别、皮肤癌诊断、事件检测和相机自动对焦。

有许多专门用于计算机视觉和图像处理的 Python 库，但 OpenCV、scikit-image 和 Pillow 这三个库足以满足您的大部分需求。让我们在接下来的部分中快速了解一下这些库。

### OpenCV

OpenCV（Open-Source Computer Vision 的缩写）是世界上最流行的开源计算机视觉库。其重点关注实时应用，例如在流媒体视频中识别人脸，但它可以完成从简单图像编辑到机器学习应用的所有工作。OpenCV 使用 C++ 编写以提高速度，但拥有一个可在 Windows、Linux、Android 和 macOS 上运行的 Python 封装器。

OpenCV 具有模块化结构，包含数千种优化算法，包括用于简单图像处理、视频分析、2D 特征框架、对象检测、对象跟踪、相机标定、3D 重建等的算法。OpenCV 将图像转换为高效的 NumPy 数组，并且由于它是用优化的 C/C++ 编写的，因此可以利用快速多核处理。

OpenCV 已有 20 多年的历史，拥有庞大且支持性强的用户群。谷歌、雅虎、微软、英特尔、IBM、索尼和本田等许多大型公司都在积极使用 OpenCV。得益于其成熟度和受欢迎程度，您可以找到许多书籍和在线教程来帮助您使用该库。

### scikit-image

开源的 scikit-image 库是 SciPy 的图像处理工具箱。其使命是成为 Python 中科学图像分析的 *参考* 库。它随 Anaconda 预安装。

scikit-image 库包含大量用于工业、研究和教育的算法和实用程序。它使用 Python 编写，并且像 OpenCV 一样，通过转换原始图片将 NumPy 数组用作图像对象。虽然它缺少一些用于实时图像处理的复杂 OpenCV 算法，但它仍然拥有许多对科学家有用的算法，包括特征检测和斑点检测。它还包含一些 OpenCV 没有的算法实现。

该库使用相当简单，文档齐全，包含大量示例和用例。所有代码都经过同行评审且质量很高。它为许多机器学习模型提供一致的接口，使学习新模型相对容易。它还提供许多选项（带有合理的默认值）来调整模型以获得最佳性能。您可以在 https://scikit-image.org/docs/stable/auto_examples/ 找到示例画廊。

### PIL/Pillow

Pillow 是 Python 图像库（PIL）的“友好”分支，PIL 是 Python 中用于图像处理的最古老的核心库之一。Pillow 运行在所有主要操作系统上，随 Anaconda 预安装，主要用于基本图像处理。

如果您不需要 OpenCV 或 scikit-image 的功能，Pillow 在 Web 项目中广泛用于图像转换，因为它更轻量且易于使用。它支持大量图像文件类型和预定义的图像增强滤镜，用于锐化、模糊、轮廓、平滑、边缘检测、调整大小、像素操作等。它对于自动处理大量图像特别有用。

### 选择图像处理库

以下是选择用于图像处理的库的一些提示。仅考虑开源库。

- 如果您的工作或研究涉及实时计算机视觉应用，您会想要学习 OpenCV。
- 如果您的数据集包含静态图像和流媒体视频的混合，您应该同时考虑 OpenCV 和 scikit-image。后者的一些方法和实用程序可以补充 OpenCV。有关这两者如何协同工作的简短示例，请访问 Adrian Rosebrock 关于检测低对比度图像的教程（https://www.pyimagesearch.com/2021/01/25/detecting-low-contrast-images-with-opencv-scikit-image-and-python/）。
- 如果您主要处理静态图像，scikit-image 或 Pillow 应该足够，并可以为您节省 OpenCV 的所有“开销”。在这两者之间，如果您经常处理图像并进行相当复杂的分析和处理，scikit-image 会更合适。
- 对于基本图像处理，例如加载图像、裁剪图像或简单过滤，Pillow 应该足够。同样，您可以直接在 NumPy 和 SciPy 的 ndimage 模块中实现大量简单操作。

## 自然语言处理库

自然语言处理（NLP）是语言学和人工智能的一个分支，旨在赋予计算机从书面和口语单词中推导意义的能力。NLP 的一些常见应用包括语音识别；文本转语音转换；机器翻译；聊天机器人；垃圾邮件检测；分词（称为 tokenization）；情感分析；光学字符识别（OCR），即将手写或印刷文本的图像转换为数字文本；当然，还有 Amazon 的 Alexa。

在更流行的 NLP 库中，有 NLTK、spaCy、Gensim、Pattern 和 TextBlob。NLTK 和 spaCy 是通用 NLP 库，将在后续部分中更详细地讨论。其他库（如 Gensim）更加专业，专注于语义分析（检测单词的含义）、主题建模（根据单词统计确定文档的含义）和文本挖掘等子学科。

### NLTK

自然语言工具包（NLTK）是 Python 中最古老、最强大且最流行的 NLP 库之一。NLTK 是开源的，可在 Windows、macOS 和 Linux 上运行。它于 2001 年作为宾夕法尼亚大学计算语言学课程的一部分创建，并在数十位贡献者的帮助下不断发展和扩展。NLTK 随 Anaconda 预安装。

由于它是由学术研究受众设计并为其服务的，NLTK 很通用，但对于快节奏的生产使用来说可能有点慢。它也被认为有点难学，不过这一点在很大程度上得到了其开发者编写的免费且有用的在线教材《使用 Python 进行自然语言处理》（http://www.nltk.org/book/）的缓解。

NLTK 的一个优势是它附带了大量语料库（文本集合）和预训练模型。因此，它可以被视为 NLP 领域学术研究人员的事实标准库。

### spaCy

spaCy 库比 NLTK 更年轻，旨在与 scikit-learn、TensorFlow、PyTorch 等机器学习框架以及 Gensim 等其他 NLP 库协同工作。它被宣传为“工业级”，意味着它可扩展、经过优化，并且对于生产应用来说非常快速。像 NLTK 一样，它拥有出色的文档，并预装了有用的语言模型。其支持社区不如 NLTK 大，但正在迅速增长，并有朝一日可能会在受欢迎程度上超过 NLTK。

### 选择 NLP 库

尽管 NLP 堆栈中有几十个库，但您只需了解其中几个即可在该领域熟练。以下是选择 NLP 库的一些指南：

- 如果您从事学术研究或其他研究工作，您可能会想花时间学习 NLTK。
- spaCy 库将对将 NLP 与机器学习模型结合使用很有帮助。
- 如果您需要高度优化的性能，请考虑 spaCy。
- 如果您只打算抓取网站并分析结果，请考虑 Pattern（https://github.com/clips/pattern/），这是一个具有基本 NLP 功能的专业 Web 矿工。
- 如果您是初学者，或计划在工作中轻度使用 NLP，请考虑 TextBlob（https://textblob.readthedocs.io/en/dev/）。TextBlob 是 NLTK 和 Pattern 库的用户友好型前端，将两者都封装在高级、易于使用的接口中。它适合学习和快速原型开发，随着您变得更加自信，可以添加功能来完善原型。
- 如果您从事主题建模和统计语义学（分析和对文档的相似性进行评分），您可能会想考虑 Gensim（https://radimrehurek.com/gensim/）。Gensim 可以通过将文档流式传输到其分析引擎并对其进行增量无监督学习来处理非常大的文件大小。其内存优化和快速处理速度是通过使用 NumPy 库实现的。Gensim 是一种专业工具，不适用于通用 NLP。
- 如果您想一次对多种语言进行 NLP，请考虑 Polyglot（https://polyglot.readthedocs.io/en/latest/index.html）。

