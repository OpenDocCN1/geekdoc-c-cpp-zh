
Now that we know how to create an adaptive mobile website, the next mobile site alternative we will discuss is a dedicated mobile website.

## DEDICATED MOBILE WEBSITES

With a dedicated mobile website, most of the concepts discussed for a dynamic mobile site still hold true. You need to decide how you want to change, rearrange, or remove content from your website for the mobile version. The difference is that you will be building the dedicated mobile website from the ground up, so you have very few restrictions and it is easier to pay attention to the details that create the optimal mobile browsing experience. This is also a good opportunity to undertake a fully responsive site design, to cover the range of phone and tablet device differences.

When planning a brand new mobile website, designing ahead of time is a must. A designer does not need to think about restrictions like the flow of columns: there is much more freedom to design a mobile site as perfectly as possible. Start with modifying your sitemap to include only the pages that people will need when browsing your mobile site. You may choose to have only a small number of key pages on the mobile site. This might allow the menu to fit horizontally across the mobile site, when the desktop version may have had too many links to do so.

Because a dedicated website will not mirror desktop content, it is also a good idea to cater site content to mobile users. Rewrite mobile content to be shorter, and appeal to any mobile-specific user needs.

Some guidelines to follow when planning and building your dedicated mobile website are outlined in the following sections.

### Keep File Sizes Small

Avoid using 32-bit PNG images, as these have the largest file size of image types used on the web. Use JPG and GIF files, and if you need transparency use 8-bit PNG files. 8-bit files support alpha transparency and render fine in modern mobile browsers.

### Increase the Size of Elements in the User Interface

Optimize size and spacing of buttons and links; a good rule of thumb is, quite fittingly, to make sure users can hit buttons easily with their thumbs when testing the site. Make sure buttons and links have large hotspots that are the actual link area, and increase font sizes and line spacing for the mobile version.

### Leverage CSS3

Many new CSS3 properties that reduce the need for design element images are well-supported by modern mobile browsers and can speed up development. Be sure to use them to the fullest extent when designing your mobile website. Here are a few examples:

- Gradients: background: linear-gradient(top, #000000 0%, #ffffff 100%);
- Border Radius (rounded corners): border-radius: 15px;
- Box Shadow: box-shadow: 10px 10px 5px #888;
- Text Shadow: text-shadow: 2px 2px 2px #000;

### Retina Images

With iPhone 4’s retina display added to the mix, the best way to create images for mobile websites has now changed. Gone are the days of the 72dpi standard web image. Because the retina display doubles the potential resolution users can see, simply double the size of your source files to serve retina resolution images. To display an icon at 32x32 pixels, create the file at 64x64 pixels, and set the image size properties to 32x32:

```
<img src="my-icon.png" width="32px" height="32px" />
```

It is important to note that this will serve double the amount of data that can be used on non-retina displays. You can also use media queries to target iPhone 4’s retina display and serve only the double resolution images to applicable devices:

```
<link rel="stylesheet" type="text/css" href="/retina.css" media="all and (-webkit-min-device-pixel-ratio: 2)" />
```

Then, in the retina-specific CSS, you can load a background image that is 64x64 pixels, and specify its dimensions as 32x32 using the `background-size` CSS property.

### Detection and Redirection

To redirect users to the mobile website, you can use a basic JavaScript option based on screen size, similar to using media queries:

```
<script type="text/javascript">
<!--
if (screen.width <= 500) {
document.location = "mobile.html";
}
//-->
</script>
```

This redirects users to your mobile website homepage when their screen widths are below the set dimensions. In this example, `mobile.html` is the mobile homepage file, which will be displayed when the website is viewed from any screen less than 500px wide — whether tablet or phone.

Users can also be redirected through JavaScript that detects the user agent. Several scripts are available to use, depending on the language with which your website is built. http://detectmobilebrowsers.com has a collection of downloadable scripts for fifteen different languages.

### Link Back to the Desktop Site

Generally, content is greatly reduced on a dedicated mobile website compared to the desktop website, so it is important to provide a link back to the regular website version. Because a dedicated mobile website has a unique URL, it’s easy to add links between the two versions. Use a media query and `display:none` to ensure the link to the desktop version appears only when someone is viewing the site from a mobile device.

### Testing

Most of the same testing methods apply for a dedicated mobile website as they do for a responsive one. You can review the initial work on a scaled-down desktop browser, and use emulators like Screendly. Native mobile devices should definitely be used for testing the website interface and usability. It is also important to test the detection and redirection to the mobile website using several major mobile device platforms.

Adobe Shadow (http://adobe.com/shadow) is a great tool to assist with on-device website testing. With it you can pair native iOS and Android devices with your computer wirelessly. Then when you refresh your site on your desktop while using the Shadow extension for Google Chrome, the native mobile browsers will automatically sync and refresh as well. You can also remotely inspect your site as rendered on the mobile browsers through your desktop browser.

### W3C MOBILEOK CHECKER

Another tool that can check if your website is mobile-friendly is the W3C mobileOK Checker (http://validator.w3.org/mobile). The Checker gives a site a percentage score (out of 100) based on a number of web standards and mobile best practices. It also explains any errors or areas in need of improvement. I would caution not to stress too much if your site performs poorly with the Checker, though. I had a hard time finding any websites, including the dedicated mobile websites of prominent businesses, that scored over 50 percent. As an example, Huffington Post (www.huffingtonpost.com) appears and functions quite nicely in mobile browsers, but scores just 25 percent in the Checker.

Some factors that trigger critical or severe errors in the Checker are not that serious, in my opinion. Any iframes on your website cause a critical error in the Checker, although most modern smartphones will render iframes just fine. In fact, using the recommended embed code from YouTube requires an iFrame, instead of embedding a Flash <object>. This was designed in large part so that YouTube could detect browser video support and serve HTML5 videos to mobile browsers that don’t support Flash.

Responsive mobile websites will have a harder time scoring well with the Checker because they still have to deal with all of the existing content and code of the desktop website. A dedicated mobile website development project can pay closer attention to fulfilling the W3C mobile recommendations. The mobileOK Checker is still a useful tool, and it is important to be aware of what mobile best practices the W3C recommends. Review the Detailed Report from the Checker and think carefully about how beneficial addressing each error will be for the website.

The next mobile website option this chapter discusses is a mobile web app, which is meant to function closer to a native mobile app than a normal website.
