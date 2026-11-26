![](bbox=[0.125, 0.135, 0.485, 0.465])

FIGURE 8.12 When a web browser displays the HTML code shown in Listing 8.2, it renders the hd.jpg image.

> > NOTE
> 
> Theoretically, you can include an image from any website with in your own pages. In those cases, the image is retrieved from the other page’s web server whenever your page is displayed. You could do this, but you shouldn’t! Not only is it bad manners because you are using the other person’s bandwidth for your own personal gain, it also can make your pages display more slowly. You also have no way of controlling when the image might be changed or deleted.
> 
> If you are granted permission to republish an image from another web page, always transfer a copy of that image to your computer and use a local file reference, such as `<img src="myimage.jpg" />` Instead of `<img src="http://www.otherserver.com/theirimage.jpg" />`. This advice is not applicable, however, when you host your images—such as photographs—at a service specifically meant as an image repository, such as Flickr (http://www.flickr.com/). Services like Flickr provide you with a URL for each image, and each URL includes Flickr’s domain in the address.

If you guessed that img stands for image, you’re right. And src stands for source, which is a reference to the location of the image file. As discussed at the beginning of this book, an image is always stored in a file separate from the text, even though it appears to be part of the same page when viewed in a browser.

Just as with the <a href> tag used for hyperlinks, you can specify any complete Internet address in the src attribute of the <img /> tag. Alternatively, if an image is located in the same folder as the HTML file, you can specify just the filename. You can also use relative addresses, such as /images/birdy.jpg or ./smiley.gif.

# # Describing Images with Text

Each <img /> tag in Listing 8.2 includes a short text message, such as alt="Half Dome". The alt stands for alternate text, which is the message that appears in place of the image itself if it does not load. An image might not load if its address is incorrect, if the user has turned off automatic image downloading in her web browser preferences, or if the Internet connection is very slow and the data has yet to transfer. Figure 8.13 shows an example of alt text used in place of an image.