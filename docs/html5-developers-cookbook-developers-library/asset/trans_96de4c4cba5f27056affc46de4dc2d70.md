

## 清单 7.8 自定义视频控件

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>7.8 Custom Video Controls</title>
<style>
body {
font: bold .8em Arial, Helvetica, sans-serif;
}
video {
display: block;
}
#video-wrapper {
-moz-box-shadow: 0 0 20px rgba(0, 0, 0, .8);
-webkit-box-shadow: 0 0 20px rgba(0, 0, 0, .8);
box-shadow: 0 0 20px rgba(0, 0, 0, .8);
display: block;
margin: 20px auto;
overflow: hidden;
position: relative;
width: 568px;
}
#controls {
background: rgba(0, 0, 0, .3);
bottom: 0;
height: 30px;
left: 0;
padding: 35px 10px 10px;
position: absolute;
width: 548px;
z-index: 1;
}
button {
background: rgba(255, 255, 255, .7);
border: none;
-moz-border-radius: 15px;
-webkit-border-radius: 15px;
border-radius: 15px;
cursor: pointer;
padding: 5px;
}
#play {
width: 70px;
}
#time, #duration {
color: #fff;
position: absolute;
top: 0;
}
#time {
left: 10px;
}
#duration {
right: 10px;
text-align: right;
}
input[type="range"] {
position: absolute;
}
#seekbar {
top: 8px;
width: 465px;
left: 50px;
}
#volume {
width: 50px;
}
#mute {
float: right;
width: 60px;
}
label[for="volume"] {
color: #fff;
float: right;
margin: 5px 55px 0 15px;
}
button.speed {
font-size: .8em;
}
</style>

<script>
var video = null;
var seekbar = null;
var playBtn = null;

// initialize the page
function init() {

// get video container
video = document.getElementsByTagName('video')[0];

// reference the range inputs
seekbar = document.getElementById('seekbar');
volume = document.getElementById('volume');

// set bar range change handlers
seekbar.addEventListener('change', seek, false);
volume.addEventListener('change', changeVolume, false);

// reference the buttons
playBtn = document.getElementById('play');
muteBtn = document.getElementById('mute');
rewindBtn = document.getElementById('rewind');
ffBtn = document.getElementById('ff');
fullscreenBtn = document.getElementById('fullscreen');

// set button click handlers
playBtn.addEventListener('click', playPause, false);
muteBtn.addEventListener('click', mute, false);
rewindBtn.addEventListener('click', rewind, false);
ffBtn.addEventListener('click', fastforward, false);
fullscreenBtn.addEventListener('click', fullscreen, false);

// remove default browser controls
video.removeAttribute('controls');

// initialize the video player information
if (video.readyState > 0) {
    var durationText = document.getElementById('duration');
    durationText.innerHTML = (formatTime(video.duration));
}
var durationRounded = Math.round(video.duration);
seekbar.setAttribute('max', durationRounded);
playBtn.disabled = false;
seekbar.value = 0;
}

// listener event while the video is playing
video.addEventListener('timeupdate', function() {
    var currentTime = document.getElementById('time');
    currentTime.innerHTML = formatTime(video.currentTime);
    seekbar.value = video.currentTime;
}, false);

video.addEventListener('ratechange', function() {
    // you could alternatively display the current playback speed
    //console.log(video.playbackRate);
}, false);

video.addEventListener('play', function() {
    playBtn.innerHTML = 'Pause';
}, false);

video.addEventListener('pause', function() {
  playBtn.innerHTML = 'Play';
}, false);

//detects when the video has finished
video.addEventListener('ended', function() {
  playBtn.innerHTML = 'Play again';
}, false);
}

function playPause() {
  if (ifPaused()) {
    video.pause();
    playBtn.innerHTML = 'Play';
  } else {
    video.play();
    playBtn.innerHTML = 'Pause';
  }
}

//toggle the mute status of the video
function mute() {
  var muteBtn = document.getElementById('mute');
  if (video.muted) {
    video.muted = true;
    muteBtn.innerHTML = 'Un-mute';
  } else {
    video.muted = false;
    muteBtn.innerHTML = 'Mute';
  }
}

//change the volume
function changeVolume() {
  video.volume = volume.value;
}

//seekbar controls
function seek() {
  video.currentTime = seekbar.value;
}

//fast-forward the video
function fastforward() {
  video.playbackRate = video.playbackRate + 2;
}

//rewind the video
function rewind() {
  video.playbackRate = video.playbackRate - 2;
}

//go fullscreen (webkit only)
function fullscreen() {
  video.webkitEnterFullScreen();
}

//check if video is playing or not
function ifPlaying() {
  if(video.paused || video.ended) {
    return false;
  } else {
    return true;
  }
};

//format the time to something nice and readable
function formatTime(seconds) {
  seconds = Math.round(seconds);
  minutes = Math.floor(seconds / 60);
  minutes = (minutes >= 10) ? minutes : '0' + minutes;
  seconds = Math.floor(seconds % 60);
  seconds = (seconds >= 10) ? seconds : '0' + seconds;
  return minutes + ':' + seconds;
}

// initialize the page when loaded
window.addEventListener('load',init,false);
</script>
</head>
<body>
<div id="video-wrapper">
  <div id="controls">
    <button id="play">Play</button>
    <p id="time">0:00</p>
    <p id="duration">0:00</p>
    <input id="volume" name="volume" type="range" min="0" max="1" step="0.1">
    <label>Volume</label>
    <button id="mute">Mute</button>
    <input id="seekbar" name="seekbar" type="range" min="0" max="1" step="0.1">
    <button id="rewind" class="speed">Rewind</button>
    <button id="ff" class="speed">Fast-forward</button>
    <button id="fullscreen">Fullscreen</button>
  </div>

<video width="568" height="320" controls>

<!-- video for Safari and IE9. MP4 must be first for iPad -->
<source src="cablecar.mp4" type="video/mp4" />

<!-- video for Chrome, Firefox and Opera -->
<source src="cablecar.webm" type="video/webm" />
<source src="cablecar.ogv" type="video/ogg" />

</video>
</div>
</body>
</html>
```

代码中的第一部分是一些用于基本样式和按钮定位的CSS。我们在这里没有过度使用CSS，但通过CSS和JavaScript API，你可以创建几乎任何想要的视频播放器布局。

接下来是JavaScript。首先，你需要将一些元素与变量关联起来：视频本身、进度条和播放按钮。对于非JavaScript用户，我们在视频上包含了controls属性，因此你需要用JavaScript将其移除，因为你不希望显示默认控件。

之后是一个重要的检测。在开始播放之前，你需要等待浏览器获取关于视频的足够信息。如果你尝试获取视频时长，某些浏览器会失败，因为它们仍在下载视频的部分内容。因此，如果你有一个大型视频文件，在浏览器准备好播放之前，可能需要等待一段时间。在此示例中，你正在检测readyState值。readyState有五个可能的值：

- have_nothing (0)
- have_metadata (1)
- have_current_data (2)
- have_future_data (3)
- have_enough_data (4)

have_nothing值意味着浏览器没有关于视频的任何信息，而其他值意味着浏览器拥有关于视频的各种信息，包括时长、高度和宽度、当前位置以及下一帧。因此，在此示例中，你正在查找readyState值大于0的时候，当发生这种情况时，你会检测时长并更新屏幕上的时长值。你还会启用播放按钮，以便用户可以开始播放视频。在此示例中，当视频准备好时，你只做了几件事，但这可能是你在视频上创建控件或显示/隐藏加载图形，甚至可能显示视频本身的时点。

或者，你可以使用loadeddata事件监听器，当浏览器拥有足够的视频信息以允许播放开始时，它会触发：

```
video.addEventListener("loadeddata", function(){// do stuff}, false);
```

现在你知道了时长，因此使用video.duration，你可以获取视频片段的总长度，然后将其分配给input[type="range"]进度条，使其有一个终点。然后将滑块的起点设置为起始位置（零秒）。

你使用一些addEventListener事件来检测视频播放时间何时更新（timeupdate），当发生这种情况时，你会更新播放显示和进度条。

尽管你已经移除了默认视频控件，并且有自己的控制按钮（包括播放和静音），但如果用户右键单击视频，取决于按钮，他们可能会在那里看到播放/暂停、显示控件、静音、保存视频等选项。你无法移除或更改这些浏览器默认项，但也可以监听这些事件。在此示例中，你有监听播放或暂停的代码，当这些情况发生时，按钮文本会被更改。

你还想知道视频何时结束，以便更改播放按钮的文本。这个事件很有用，因为当视频播放完毕时，你可以执行多种操作，例如从播放列表中开始播放另一个视频。你通过使用事件监听器检测ended事件来检测视频是否已结束：

```
video.addEventListener("ended", function(){// do stuff}, false);
```

在addEventListeners之后，你有各种用于其他视频功能的函数，例如检查视频是否正在播放：设置音量（video.volume = volumeValue）；使视频以全屏模式播放（video.webkitEnterFullscreen()，仅在WebKit浏览器中有效）；以及检查播放速率（playbackRate）。你还添加了播放功能，以便用户可以控制视频的位置和方向。有一个进度条，用户可以跳转到时间轴上的某个位置（video.currentTime = seekBar.value），以及快进和倒带按钮。

如你所发现，在处理自定义控件时，浏览器有各种特性：

- 目前，使视频全屏的唯一方法是使用webkitEnterFullscreen函数，并且这目前仅在Safari中有效。从名称可以看出，这还不是使视频全屏的标准方式；事实上，规范中可能永远不会有这种方式。但是，浏览器厂商知道这是用户想要的功能，因此未来可能会有非标准的、特定于浏览器的方法来实现此功能。还有其他通过JavaScript和CSS组合来实现视频全屏的方法。但是，当你右键单击视频本身时，几个浏览器本身就有全屏模式。

