# 3.10.9.2 DETECTING IF PDF PAGE IS TEXT OR IMAGE

The Portable Document Format (PDF) is a versatile file type that can contain a mix of text, images, and other data. Often, it's important to differentiate between these different types of content. For instance, you might need to know whether a given page is primarily made for readable text or if it's mostly an image, such as in the case of a scanned document.

To perform this analysis, we can use Poppler, a free and open-source library used for rendering PDF documents. However, Poppler does not natively support detailed analysis of image content within a PDF. Instead, we can use Poppler to extract text content, which indirectly gives us information about whether a page is image-based (like a scanned document) or text-based.

Consider the following C code example:

```
#include <poppler.h>

int main() {
    PopplerDocument *doc;
    GError *error = NULL;
    gchar *uri;

    uri = g_filename_to_uri("example.pdf", NULL, &error);

    doc = poppler_document_new_from_file(uri, NULL, &error);
    g_free(uri);
}
```