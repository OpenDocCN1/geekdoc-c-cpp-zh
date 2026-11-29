When you look at the HTML source of the chart's page, you can see that now the <img> tag uses a direct reference to the picture file:

```
<img id="Chart1" src="/ChartImages/ChartPic_000001.png706b79a20-fae8-4f7f-a1c2-2e55a3c9b3d9" alt="" style="height:400px;width:600px;border-width:0px;" />
```

# Changing the Image File Format

You can change ImageType property to define the file type of the image to be rendered for the chart. This property takes its value from the ChartImageType enumeration. You do not have too many options, and there is no way to select any subtype for a selected image type. Table 16-1 summarizes the types you can choose from, and gives you several hints for which scenarios to use them in.

| IMAGETYPE VALUE | DESCRIPTION |
|---|---|
| BMP | This is an uncompressed BMP format with 32-bit pixel depth. An image with 600x400 pixels takes about 938 KB. This format requires much more bandwidth than the others to transfer the picture over the network. However, on the server side, it may require fewer CPU cycles to render than the others, because of the lack of compression. Use this format only when you explicitly need a BMP format on the client — or on the server side for further processing. |
| JPEG | The well-known JPEG format produces a high picture quality by default. You can use the Compression property to define the JPEG compression value (between 0 and 100, where 0 provides the best picture quality, 100 the worst). For the 600x400 pixels picture shown in Figure 16-3, it provides the size of 58 KB and 15 KB with Compression set to 0 and 80, respectively. This format can produce the smallest files in size — for the price of quality degradation. You can effectively use this format for charts with few colors and large areas having the same color and tone. |
| PNG | As the default format for chart images, the PNG format is the best in most scenarios. It provides a lossless compression for chart images, and so it keeps their quality high with a relatively small size. The compression algorithm used by PNG is especially great for chart-like bitmaps, and often produces smaller files than JPEG. The picture in Figure 16-3 produces a PNG file with a size of 18 KB. In contrast, the JPEG file takes 58 KB. Unless you have some special reason, use the PNG format type. |