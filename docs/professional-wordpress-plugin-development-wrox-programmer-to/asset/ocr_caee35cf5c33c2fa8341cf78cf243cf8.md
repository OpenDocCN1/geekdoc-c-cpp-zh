```
$id = absint( $_REQUEST['post_id'] );
$content = preg_replace( '*<.*<span id="more-$id"></span>*is', '', $content );
return $content;
}
```

```
(function($) {
    $('.more-link').click(function() {
        var link = this;
        $('#link').html('loading...');
        var post_id = $('#link').attr('href').replace(/^.*#more-/, '');
        var data = {
            action: 'boj_ajax_ajax',
            post_id: post_id
        };
        $.get(boj_arm.ajaxurl, data, function(data) {
            $('#link').after(data).remove();
        });
        return false;
    });
})(jQuery);
```

# # Another Example: Frontend Comment Deletion

You are now going to make another plugin that can enable a user with sufficient privileges to instantly delete comments from the frontend, on the post page without waiting for the page to refresh, as shown in Figure 12-6.

![](bbox=[0.117, 0.642, 0.786, 0.905])