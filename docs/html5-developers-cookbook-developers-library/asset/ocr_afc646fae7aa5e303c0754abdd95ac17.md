# Intermediate Recipe: Creating a Video with Subtitles and Captions

```
useBarDefaultStyle : false
});
```

```
$('.video-sub-container').append('<a title="show/hide video subtitles" id="subtitlestoggle" href="#">Show subtitles</a>');
$('.video-sub-bar').hide();
$('#subtitlestoggle').click(function() {
    $(this).text($(this).text() == 'Show subtitles' ? 'Hide subtitles' : 'Show subtitles');
    $('.video-sub-bar').toggle();
});
```

```
<script>
<style>
body {
    font-family: arial, Arial, Helvetica, sans-serif;
}
.video-sub-container {
    width: 640px;
}
.video-sub-bar {
    background: black;
    bottom: 40px;
    color: yellow;
    font-size: 1.3em;
    font-weight: bold;
    padding: 10px 20px;
    position: absolute;
    text-align: center;
    width: 560px;
}
#subtitlestoggle {
    background: black;
    color: yellow;
    display: block;
    font-weight: bold;
    padding: 10px;
    position: absolute;
    right: 0;
    text-decoration: none;
    top: 0;
}
.subtitlestoggle:hover {
    text-decoration: underline;
}
</style>
```