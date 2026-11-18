![](bbox=[0.41, 0.1, 0.67, 0.22])

# Figure 5.23 CSS3 used to target different states of form fields

When the field is active but is empty or contains invalid content, the box is red with an error image displayed. If the content is good, then the field changes to green with a tick image. All this without JavaScript!

# Listing 5.13 New CSS3 Options for Form Elements

```
```css
<style>
* (margin: 0; font: 13px tahoma, verdana, sans-serif; padding: 0;)
form (padding-top: 10px; width: 310px;)
li (clear: both; list-style-type: none; margin: 0 0 10px;)
label (display: block; float: left; margin: 0 10px 0 0; padding: 5px; text-align:
▶right; width: 100px)
input (background-position: 3px 5px; background-repeat: no-repeat; border-radius:
5px; padding: 5px 5px 25px; width: 155px;)
input:focus (outline: none;)
input:invalid:required (background-image: url(asterisk.png); box-shadow: 0px 0px
5px #f0bb1b; border: 2px solid #f0bb1b;)
input:focus:invalid (background-image: url(invalid.png); box-shadow: 0px 0px 5px
#b01212; border: 2px solid #b01212;)
input:valid (background-image: url(accept.png); border: 2px solid #7ab256;)
input[type=submit] (background: #7ab256; border: none; box-shadow: 0px 0px 5px
#7ab256; color: #fff; cursor: pointer; float: right; font-weight: bold;
padding-left: 5px; width: auto;)
</style>
<ol>
<li><label for="tel">Tel:</label><input placeholder="eg. 012345" required
type="tel" id="tel" name="tel" /></li>
<li><label for="website">Website:</label><input required type="url"
id="website" name="website" /></li>
<li><label for="email">Email:</label><input required type="email" id="email"
name="email" /></li>
<li><input type="submit" value="Send the form" /></li>
</ol>
```
```

We will not cover all the new CSS options, but in Figure 5.20 we have used the following pseudoclasses from the CSS3 Basic User Interface Module (www.w3.org/TR/css3-ui):