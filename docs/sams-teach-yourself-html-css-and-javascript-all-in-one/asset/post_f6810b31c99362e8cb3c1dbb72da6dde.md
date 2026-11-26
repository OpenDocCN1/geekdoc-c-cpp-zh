
**NOTE**
It doesn't matter to the web server, web browser, or end user where you put your images, as long as you know where they are and as long as you use the correct paths in your HTML code.

**NOTE**
The <img /> tag also supports a title attribute that is used to describe an image. Unlike the alt attribute, the title attribute is truly intended to provide an image description with the assumption that the image is visible. The alt attribute serves a more important purpose and is put into play primarily when an image cannot be displayed, such as when a blind user is “viewing” a page using supplementary screen-reading software. The alt attribute is required, but it’s a good idea to provide both alt and title attributes if you want to ensure that your images are all well-described.

Insert the following HTML tag at the point in the text where you want the image to appear. Use the name of your image file instead of *myimage.gif*: `<img src="myimage.gif" alt="My Image" />`

If your image file were in the images directory below the document root, you would use the following: `<img src="/images/myimage.gif" alt="My Image" />`

Both the src and the alt attributes of the <img /> tag are required in XHTML web pages. The src attribute identifies the image file, and the alt attribute enables you to specify descriptive text about the image, the latter of which is intended to serve as an alternative to the image in the event that a user is unable to view the image. You’ll read more on the alt attribute later, in the section “Describing Images with Text.”

As an example of how to use the <img /> tag, Listing 8.2 inserts an image at the top of the page, before a paragraph of text. Whenever a web browser displays the HTML file in Listing 8.2, it automatically retrieves and displays the image file, as shown in Figure 8.12.

## LISTING 8.2 Using the <img /> Tag to Place Images on a Web Page

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>A Spectacular Yosemite View</title>
</head>

<body>
<h1>A Spectacular Yosemite View</h1>
<p><img src="hd.jpg" alt="Half Dome" /></p>
<p><strong>Half Dome</strong> is a granite dome in Yosemite National
Park, located in northeastern Mariposa County, California, at the eastern
end of Yosemite Valley. The granite crest rises more than 4,737 ft
(1,444 m) above the valley floor.</p>
<p>This particular view is of Half Dome as seen from Washburn
Point.</p>
</body>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_171_0.png)

If you guessed that img stands for *image*, you’re right. And src stands for *source*, which is a reference to the location of the image file. As discussed at the beginning of this book, an image is always stored in a file separate from the text, even though it appears to be part of the same file when viewed in a browser.

Just as with the <a href> tag used for hyperlinks, you can specify any complete Internet address in the src attribute of the <img /> tag. Alternatively, if an image is located in the same folder as the HTML file, you can specify just the filename. You can also use relative addresses, such as /images/birdy.jpg or ../smiley.gif.

## Describing Images with Text

Each <img /> tag in Listing 8.2 includes a short text message, such as alt="Half Dome". The alt stands for *alternate text*, which is the message that appears in place of the image itself if it does not load. An image might not load if its address is incorrect, if the user has turned off automatic image downloading in her web browser preferences, or if the Internet connection is very slow and the data has yet to transfer. Figure 8.13 shows an example of alt text used in place of an image.

FIGURE 8.12 When a web browser displays the HTML code shown in Listing 8.2, it renders the HalfDome.jpg image.

> NOTE
> Theoretically, you can include an image from any website within your own pages. In those cases, the image is retrieved from the other page’s web server whenever your page is displayed. You could do this, but you shouldn’t! Not only is it bad manners because you are using the other website’s bandwidth for your own personal gain, it also can make your pages display more slowly. You also have no way of controlling when the image might be changed or deleted.

If you are granted permission to republish an image from another web page, always transfer a copy of that image to your computer and use a local file reference, such as <img src="myimage.jpg" /> instead of <img src="http://www.otherserver.com/theirimage.jpg" />. This advice is not applicable, however, when you host your images—such as photographs—a service specifically meant as an image repository, such as Flickr (http://www.flickr.com/). Services like Flickr provide you with a URL for each image, and each URL includes Flickr’s domain in the address.

FIGURE 8.13 Users will see alt messages when images do not appear.

![](img/dc3540d1870e97001a88e6a215b15714_172_0.png)

Even when graphics have fully loaded and are visible in the web browser, the alt message typically appears in a little box (known as a *tool tip*) whenever the mouse pointer passes over an image. The alt message also helps any user who is visually impaired (or is using a voice-based interface to read the web page).

You must include a suitable alt attribute in every <img /> tag on your web page, keeping in mind the variety of situations in which people might see that message. A brief description of the image is usually best, but web page authors sometimes put short advertising messages or subtle humor in their alt messages; too much humor and not enough information is frowned upon, however. For small or unimportant images, it’s tempting to omit the alt message altogether, but it is a required attribute of the <img /> tag. This doesn’t mean your page won’t display properly, but it does mean you’ll be in violation of the latest XHTML standards. I recommend assigning an empty text message to alt if you absolutely don’t need it (alt=""), which is sometimes the case with small or decorative images.

The title attribute is not required by the <img /> tag, but it functions similarly to the alt attribute; in fact, the title attribute supersedes the alt attribute for tool tips if both attributes are present. Knowing this, the best approach for describing images via text is to use both the alt attribute and the title attribute to provide relevant notation or helpful hints about the image that you think might be useful when viewed as a tool tip or via screen reader software.

## Specifying Image Height and Width

Because text moves over the Internet much faster than graphics, most web browsers display the text on a page before they display images. This gives users something to read while they’re waiting to see the pictures, which makes the whole page seem to load faster.

You can make sure that everything on your page appears as quickly as possible and in the right places by explicitly stating each image’s height and width. That way, a web browser can immediately and accurately make room for each image as it lays out the page and while it waits for the images to finish transferring.

For each image you want to include in your site, you can use your graphics program to determine its exact height and width in pixels. You might also be able to find these image properties by using system tools. For example, in Windows, you can see an image’s height and width by right-clicking on the image, selecting Properties, and then selecting Details. After you know the height and width of an image, you can include its dimensions in the `<img />` tag, like this:

```
<img src="my_image.gif" alt="Fancy Picture" width="200" height="100" />
```

## Aligning Images

Just as you can align text on a page, you can align images on the page using special attributes. Not only can you align images horizontally, you also can align them vertically with respect to text and other images that surround them.

## Horizontal Image Alignment

As discussed in Chapter 5, “Working with Fonts, Text Blocks, and Lists,” you can use `<div style="text-align:center">`, `<div style="text-align:right">` and `<div style="text-align:left">` to align an element to the center, to the right margin, or to the left margin. These style settings affect both text and images and can be used within the `<p>` tag as well.

Like text, images are normally lined up with the left margin unless a style="text-align:center" or style="text-align:right" setting indicates that they should be centered or right-justified. In other words, left is the default value of the text-align style property.

The height and width specified for an image doesn’t have to match the image’s actual height and width. A web browser will try to squish or stretch the image to display whatever size you specify. However, this is generally a bad idea because browsers aren’t particularly good at resizing images. If you want an image to display smaller, you’re definitely better off resizing it in an image editor.
