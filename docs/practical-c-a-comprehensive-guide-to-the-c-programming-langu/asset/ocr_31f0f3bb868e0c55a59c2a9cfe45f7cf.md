```
```c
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

cairo_surface_t *surface = cairo_image_surface_create(CAIRO_FORMAT_ARGB32, width,
height);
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
```