![](bbox=[0.19, 0.06, 0.69, 0.56])

FIGURE 18-10 Distinct pages don't automatically share the output of the same user control.

By default, distinct pages don't share the output of the same cacheable user control. Each page will maintain its own copy of the user control response, instead. Implemented to guarantee total separation and avoid any sort of conflicts, this feature is far more dangerous than one might think at first. It might lead to flooding the Web server memory with copies and copies of the user control responses—one for each varying parameter or control property and one set for each page that uses the control.

To allow distinct pages to share the same output of a common user control, you need to set the Shared attribute to true in the user control's @OutputCache directive.

```
<%@ OutputCache Duration="30" VaryByParam="None" Shared="true" %>
```

# Fragment Caching in Cacheable Pages

If you plan to cache user controls—that is, if you're trying for partial caching—it's probably because you just don't want to, or cannot, cache the entire page. However, a good question to ask is this: What happens if user controls are cached within a cacheable page?