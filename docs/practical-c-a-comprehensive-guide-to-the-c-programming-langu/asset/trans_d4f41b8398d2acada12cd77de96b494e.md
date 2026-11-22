

```
return 0;
}
```

该程序首先使用 `g_filename_to_uri` 函数将文件路径转换为 URI。然后，它使用 `poppler_document_new_from_file` 从文件创建一个新的 `PopplerDocument`。如果无法创建文档，程序将打印错误消息并退出。

然后，程序使用 `poppler_document_get_n_pages` 获取文档中的页数，并遍历每一页。对于每一页，它使用 `poppler_document_get_page` 创建一个 `PopplerPage` 对象，使用 `poppler_page_get_text` 提取页面中的文本，打印文本，然后清理 `PopplerPage` 和文本。

最后，程序在退出前清理 `PopplerDocument`。

## 构建程序

要构建程序，您需要对其进行编译，并链接到 Poppler 和 GLib 库。如果您使用 CMake 之类的构建系统，可以将以下行添加到 `CMakeLists.txt` 文件中以指定这些库：

cmake:

```
include_directories(/usr/include/glib-2.0 /usr/lib/glib-2.0/include /usr/include/poppler/glib)
target_link_libraries(your_program_name poppler-glib gobject-2.0 glib-2.0)
```

然后，您可以像平常一样构建程序。

这只是使用 Poppler 可以实现的基本示例。Poppler 库支持 PDF 格式的更多功能，包括图形、表单字段和注释。通过探索 Poppler API，您可以构建更复杂的用于处理 PDF 文档的应用程序。

### 3.10.9.2 检测 PDF 页面是文本还是图像

可移植文档格式（PDF）是一种多功能文件类型，可以包含文本、图像和其他数据的混合体。通常，区分这些不同类型的内容非常重要。例如，您可能需要知道给定页面主要是用于可读文本，还是主要是图像（例如扫描文档的情况）。

要执行此分析，我们可以使用 Poppler，这是一个用于渲染 PDF 文档的免费开源库。但是，Poppler 本身不支持对 PDF 中图像内容进行详细分析。相反，我们可以使用 Poppler 提取文本内容，这间接地告诉我们页面是基于图像的（如扫描文档）还是基于文本的。

请参考以下 C 代码示例：

```
#include <poppler.h>

int main() {
    PopplerDocument *doc;
    GError *error = NULL;
    gchar *uri;

    uri = g_filename_to_uri("example.pdf", NULL, &error);

    doc = poppler_document_new_from_file(uri, NULL, &error);
    g_free(uri);

    if (doc == NULL) {
        g_print("Error creating document\n");
        return 1;
    }

    int num_pages, i;
    num_pages = poppler_document_get_n_pages(doc);

    for (i = 0; i < num_pages; i++) {
        PopplerPage *page;
        gchar *text;

        page = poppler_document_get_page(doc, i);
        text = poppler_page_get_text(page);

        if (*text)
            g_print("Page %d contains text\n", i+1);
        else
            g_print("Page %d does not contain text\n", i+1);

        g_free(text);
        g_object_unref(G_OBJECT(page));
    }

    g_object_unref(G_OBJECT(doc));

    return 0;
}
```

该程序打开一个 PDF 文件并遍历每一页，尝试提取文本。对于每一页，如果文本提取返回非空字符串，我们推断该页面包含文本内容。如果提取返回空字符串，我们推断该页面不包含（可读）文本。

请注意，这种方法有些间接，并且有其局限性。它无法区分完全是图像的页面（如扫描文档）和空白页面，或包含非文本元素的页面。要做出这种区分，您需要对每个页面使用图像分析技术。

此外，如果您的 PDF 包含经过光学字符识别（OCR）处理的扫描文档，则这些文档中的文本将是可提取的，尽管从视觉上看它们可能显示为图像。

总之，虽然 Poppler 不提供直接区分文本和图像内容的方法，但它为我们提供了工具来做出合理的推断，尤其是在文本提取任务的背景下。如需更详细的图像分析，请考虑将其他库或工具集成到您的工作流中。

### 3.10.9.3 将特定 PDF 页面转换为图像

在需要将 PDF 的特定页面转换为图像的场景中，Poppler 实用程序 `pdftoppm` 提供了一个高效的解决方案。它允许您使用 `-f` 和 `-l` 标志分别指定要转换的第一页和最后一页。转换单个页面时，只需将两个标志都设置为所需的页码即可。

例如，要仅将 PDF 的第三页转换为图像，您可以执行以下命令：

bash:

```
pdftoppm -png -r 300 -f 3 -l 3 input.pdf output
```

在上述命令中：

- `-f 3` 将要转换的第一页指定为第 3 页。
- `-l 3` 将要转换的最后一页指定为第 3 页。

因此，此命令仅将输入 PDF 的第三页转换为图像。

`pdftoppm` 实用程序可以直接从 C 程序使用 `system()` 函数调用。以下是一个示例：

C:

```
#include <stdlib.h>

int main() {
    system("pdftoppm -png -r 300 -f 3 -l 3 input.pdf output");
    return 0;
}
```

这个简单的程序将执行 `pdftoppm` 命令，将 "input.pdf" 的第三页转换为分辨率为 300 DPI 的 PNG 图像。生成的图像文件将保存为当前工作目录中的 "output-3.png"。

注意：如果您使用用户提供的输入，使用 `system()` 函数时要非常谨慎。始终确保彻底清理输入，以防止潜在的安全风险，因为 `system()` 函数可以执行任意 shell 命令。例如，攻击者可能提供类似 `"; rm -rf /"` 的文件名，当传递给 `system()` 时会产生毁灭性的影响。使用此函数时，始终验证和清理用户输入。

### 3.10.9.4 使用 Poppler 的 C API 将 PDF 页面转换为图像

在 C 中处理 PDF 文件时，您可能会遇到需要将 PDF 页面转换为图像的场景。这在处理 OCR（光学字符识别）任务时尤其相关，此时需要从扫描图像中提取 PDF 的文本内容。实现此目标的一种方法是利用 Poppler 库的 C API，它允许与 PDF 文件进行广泛的交互。

作为实际示例，假设您需要将页面转换为分辨率为 300 DPI（每英寸点数）的图像。该过程涉及使用 `cairo_scale()` 函数缩放 Cairo 上下文。这种缩放是必要的，因为在 PDF 坐标系统中，1 个单位相当于 1/72 英寸。要实现 300 DPI 的分辨率，我们需要按 300/72 进行缩放，约为 4.1667。

以下代码演示了此过程：

C:

```
#include <poppler.h>
#include <cairo.h>

int main() {
    PopplerDocument *doc;
    GError *error = NULL;
    gchar *uri;
    int page_num = 1; // Page number to convert

    uri = g_filename_to_uri("input.pdf", NULL, &error);

    doc = poppler_document_new_from_file(uri, NULL, &error);
    g_free(uri);

    if (doc == NULL) {
        g_print("Error creating document\n");
        return 1;
    }

    PopplerPage *page = poppler_document_get_page(doc, page_num - 1);
    if (page == NULL) {
        g_print("Error, page not found\n");
        return 1;
    }

    double width, height;
    poppler_page_get_size(page, &width, &height);

    double scale = 300.0 / 72.0; // Scale factor for 300 DPI
    width *= scale;
    height *= scale;

    cairo_surface_t *surface = cairo_image_surface_create(CAIRO_FORMAT_ARGB32, width, height);
    cairo_t *cr = cairo_create(surface);

    cairo_scale(cr, scale, scale); // Apply the scale to the Cairo context

    poppler_page_render(page, cr);
    cairo_surface_write_to_png(surface, "output-300dpi.png");

    cairo_destroy(cr);
    cairo_surface_destroy(surface);
    g_object_unref(page);
    g_object_unref(doc);

    return 0;
}
```
