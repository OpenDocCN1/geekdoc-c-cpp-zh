

这是一个使用同一张图片三次的示例，每次通过不同的 ghost 将其附加到插件上：

```
<img id='a' src='ghost.png' />
<img id='b' src='ghost.png' />
<img id='c' src='ghost.png' />
```

```
<script>
window.onload = function()
{
    PulsaeOnMouseover ('a', 100, 66, 500)
    PulsaeOnMouseover ('b', 66, 100, 750)
    PulsaeOnMouseover ('c', 100, 0, 1000)
}
</script>
```

第一张图片设置为在不透明度 100 和 66 之间脉冲变化，因此每次脉冲时它会变浅三分之一，然后恢复，持续时间为 500 毫秒。第二张图片的默认不透明度为 66，淡出值为 100 毫秒，而不是淡出，实际上每次脉冲时它会变暗约三分之一，然后再变亮，完成需要四分之三秒。最后一张图片仅在完全不透明和零不透明之间来回淡出，持续一秒。

## The Plug-in

```
function PulsaeOnMouseover(id, op1, op2, msecs)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PulsaeOnMouseover(id[j], op1, op2, msecs)
        return
    }

    var finish = false
    var id

    Opacity(id, op1)
    O(id).FA_Level = op1
    O(id).onmouseover = PulsaeOn
    O(id).onmouseout = function() { finish = true }

    function PulsaeOn()
    {
        var faded = false
        finish = false

        if (iid) clearInterval(iid)
        iid = setInterval(DoPulsate, INTERVAL)

        function DoPulsate()
        {
            if (!faded && O(id).FA_Level == op1)
            {
                if (finish) clearInterval(iid)
                else
                {
                    Fade(id, op1, op2, msecs / 2, 0)
                    faded = true
                }
            }
            else if (O(id).FA_Flag)
            {
                Fade(id, op2, op1, msecs / 2, 0)
                faded = false
            }
        }
    }
}
```

## CHAPTER 11

## Cookies, Ajax, and Security

When developing with JavaScript, you often need ways to store and retrieve data from both the user’s web browser and the web server. This chapter provides you with the plug-ins you need to manage the transfer of cookies between the web document and browser and to handle Ajax calls between the browser and web server.

There are also a couple of plug-ins you can use to bust a web page out of frames if it has been loaded inside one and to allow you to put your e-mail address in a web document in such a way that it is easily clickable or copyable by a surfer, but not by web bots that harvest e-mail addresses for spamming.

## 84 ProcessCookie()

With this plug-in, you can save cookies to a user’s computer and read them back again later. This lets you keep track of user names, shopping carts, or any data you need to keep current as a user browses your site and changes pages. Figure 11-1 shows the cookie ‘username’ being read back and its value displayed using an alert() message.

### About the Plug-in

This plug-in can save a cookie, read it in from the computer, or delete it. It requires the following arguments:

- action The action to take with the cookie, out of ‘save’, ‘read’, or ‘erase’
- name The cookie’s name
- value The value to be stored in the cookie
- seconds The number of seconds after which the cookie should expire
- path The domain and path to which the cookie applies
- domain The domain name of the website, such as mydomain.com
- secure If this has the value 1, the browser should use SSL when sending the cookie

![](img/faacab81da20861e0f8059a56e67dfa4_351_0.png)

FIGURE 11-1 Setting and reading cookie values with this plug-in

### Variables, Arrays, and Functions

| date | Local variable containing a new date object |
| :--- | :--- |
| expires | Local variable containing the expiry time and date |
| start | Local variable set to point to the start of cookie data |
| end | Local variable set to point to the end of cookie data |
| document.cookie | The cookie property of the document used for accessing the cookie |
| toGMTString() | Function to convert a date to Greenwich Mean Time |
| Date() | Function to return a new date object |
| setTime() | Function to set a time |
| getTime() | Function to return a time |
| indexOf() | Function to return the location of one string within another |
| substring() | Function to return a portion of a string |
| escape() | Function to encode a string to a form suitable for transferring over the internet |
| unescape() | Function to decode an escaped string |

### How It Works

This program is in three parts. The first is executed when the action argument contains the value 'save'. It creates a new date object and sets it to the current time and date, like this:

```
var date = new Date()
date.setTime(date.getTime() + seconds * 1000)
```

### Saving a Cookie

Next, the expires variable is given the correct value to make the cookie expire in seconds seconds, the path variable is assigned the path on the server to which the cookie applies, the domain and secure arguments are added (if they have values), and the cookie is set by assigning these values to document.cookie, as follows:

```
var expires = seconds ? '; expires=' + date.toGMTString() : ''
path = path ? '; path=' + path : ''
domain = domain ? '; domain=' + domain : ''
secure = secure ? '; secure=' + secure : ''
document.cookie = name + '=' + escape(value) + expires + path
```

### Reading a Cookie

In the next section, a cookie is read back from the computer, starting by checking whether or not there are any existing cookies on the computer; if there are not, the value false is returned:

```
if (!document.cookie.length) return false
```

Otherwise, the cookie is looked up by setting the variable start to point to the string containing the value in name followed by the = sign, by using a call to indexOf(). If it is not found, a value of -1 is returned, so the value false is returned by the plug-in:

```
var start = document.cookie.indexOf(name + '=')
if (start == -1) return false
```

If both these tests pass, then the cookie has been found, so start is set to point to the portion of the cookie string directly after the name and = sign:

```
start += name.length + 1
```

The variable end is then set to the end of the string by finding the character ; that terminates all cookie strings bar the last one:

```
var end = document.cookie.indexOf(';', start)
```

If it is not found, it means this was the last cookie and it is the end of the string. Therefore, the following line of code returns either the location of the following , or the end of the string and places it back in end:

```
end = (end == -1) ? document.cookie.length : end
```

Finally, the cookie value is returned:

```
return unescape(document.cookie.substring(start, end))
```

### Erasing a Cookie

The code to erase a cookie makes use of a recursive call by passing the cookie name and a value of the empty string, along with a time one minute in the past, back to itself with an action argument of 'save':

```
ProcessCookie('save', name, '', -60)
```

### How To Use It

To use this plug-in, put the action in the action argument, which should be a value of 'save', 'read', or 'erase', and then pass the cookie's name and any other values needed.

For example, to set the cookie 'password' to the value 'mypass' with an expiry date of one hour from now, you would use the following:

```
ProcessCookie('save', 'password', 'mypass', 60 * 60, '/')
```

Once a cookie has been set, you can read it back like this:

```
value = ProcessCookie('read', 'password', '', '', '/')
```

Or, you can delete a cookie like this:

```
ProcessCookie('erase', 'password', '', '', '/')
```

The final path argument specifies which part of the server the cookie applies to. The value of '/' means that everywhere, from the document root upward, can access the cookie. However, you can restrict the scope by, for example, changing the path to a subfolder such as '/chat/'. Or you can simply omit the argument to give the same scope as if it had the value '/'. If you do so, you can also shorten the calls used to read and erase the cookie, like this:

```
value = ProcessCookie('read', 'password')
ProcessCookie('erase', 'password')
```

Remember that the path (or no path) you use must be the same for all accesses to the same cookie, otherwise you will not be able to reliably read and write it. Also, you will probably not need to use the domain and secure arguments, which is why I omitted them from the preceding examples, but if you do they are available.

Here's an example that lets you test that cookies are being reliably transferred:

```
<script>
window.onload = function()
{
    value = ProcessCookie('read', 'username')
    if (value == false)
        alert("The value returned for 'username' is: \"" + value + "\"")
    else alert("The cookie 'username' has no value.")
    alert("Click OK to store cookie 'username' with the value 'fred'")
    ProcessCookie('save', 'username', 'fred', 60 * 60 * 24)
    alert("Click OK to retrieve the cookie")
    value = ProcessCookie('read', 'username')
    if (confirm("The value returned for 'username' is: \"" + value +
        "\n\nNow, either click [OK] to delete the cookie, and then\n" +
        "reload the page to see if the cookie has been erased.\n\nOr" +
        "click [Cancel] to do nothing, and then reload the page to " +
        "see if it has retained its value.\n\n"))
        ProcessCookie('erase', 'username')
}
</script>
```

This JavaScript first fetches the cookie 'username' and, if it has a value, it is displayed. The first time you load this page, that cookie won't exist so you'll see an alert pop up and tell you so.

Next, the cookie is created and assigned the value 'fred', with alert messages before and after so you can see the result of each action.

Finally, a confirm dialog is called up in which you can either click the OK button to erase the cookie or the Cancel button to leave it alone. I suggest you click OK and then reload the page to see that the cookie has been erased. Then follow through the alerts again, but this time click the Cancel button and reload the page, and you'll see that the cookie's value has been retained.

