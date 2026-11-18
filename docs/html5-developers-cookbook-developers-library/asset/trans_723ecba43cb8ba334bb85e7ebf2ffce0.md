
</ul>
<p>音频来自 <a href="http://beatstorm.com">beatstorm.com</a>：<a
href="http://www.vocaldownloads.com">vocaldownloads.com</a>；<a
href="http://www.freesound.org">freesound.org</a></p>
</body>
</html>

首先，你隐藏默认控件并使用 CSS 显示一个播放按钮。当用户点击音频元素时，你检查文件是否已暂停。如果未暂停，则使用 play 方法开始播放音频。如果文件正在播放，则使用 pause 方法暂停文件。在播放或暂停时，你切换一个类以显示不同的按钮操作。当你暂停音频时，你实际上是通过将 currentTime 设置回 0 来停止它。而在音轨播放期间，你使用 timeupdate 监听器事件来显示音轨已播放多长时间。

> **与节拍混音器相关的浏览器怪癖**
> 
> 此配方存在一些浏览器怪癖。首先，Firefox 4 不支持 loop 属性，因此音频轨道不会自动重复，不过你可以通过 JavaScript 自行检测音轨何时结束并再次播放来实现这一点。其次，虽然 JavaScript 可以在 IE9 和 Safari 中工作，但此配方在这些浏览器中无法运行，因为这些浏览器尚不支持对音频元素进行样式设置。如果你删除隐藏 controls 属性的那行代码，那么它在这些浏览器中可以正常工作。或者，你可以设置 li 的样式来容纳播放/停止图标。

## 高级配方：
添加流媒体电台

在本章迄今为止，你一直在研究播放“物理”文件（.mp3 和 .ogg），但流媒体内容呢？传统上我们一直需要 Flash 来流式传输音频，但现在你可以原生实现。在此配方中，你将使用一个公开可用的广播流 JSON 列表。使用 API 事件（包括 onerror、play 和 volume），用户可以从下拉列表中选择一个流，它将开始播放。多酷啊？这是浏览器中的互联网广播，无需任何插件。你可以在图 8.3 中看到播放器的预览，此配方的代码在清单 8.6 中。
这些流采用 OGG 或 MP3 格式，OGG 流将在 Firefox、Opera 和 Chrome 中工作。MP3 流将在 Chrome、IE9 和 Safari 中工作。如果该浏览器不支持该格式，则将显示错误消息。

- 1. 使用 HTML 和 CSS 创建播放器的布局和控件。
- 2. 创建一个基于 JSON 的电台及其 URL 列表。
- 3. 如果发生错误，则使用 API 检测错误类型。
- 4. 将每个电台作为选项添加到电台列表中。
- 5. 当选择一个电台时，触发 setStation 函数，它会更改音频元素的 src 并立即播放。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_228_0.png)

图 8.3 HTML5 音频流播放器，在 Chrome 中查看

## 清单 8.6 流媒体电台播放器

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>8.6 Streaming Radio Player</title>
</script>
<!-- local variables for elements
var radioPlayer;
var radioStatus;
var radioControls;
var volumeControl;
var buttonPlayPause;

// Define our JSON list of stations
var stations = { "entries":[
	{"name":"Absolute Radio Classic Rock",
	"url":"http://ogg.a3.ac34763.net/vc160.ogg",
	"type":"ogg"},
	{"name":"Absolute Radio DAB",
	"url":"http://ogg.a3.ac34763.net/vr160.ogg",
	"type":"ogg"},
	{"name":"Absolute Radio 80s",
	"url":"http://ogg.a3.ac34763.net/a8160.ogg",
	"type":"ogg"},
	{"name":"Absolute Radio 90s",
	"url":"http://ogg2.aa34763.net/a9160.ogg",
	"type":"ogg"},
	{"name":"BBC World Service",
	"url":"http://vprbbc.streamguys.net:80/vprbbc24.mp3",
	"type":"mp3"},
	{"name":"Classic FM London",
	"url":"http://media-ice.musicradio.com:80/ClassicFMMP3",
	"type":"mp3"},
	{"name":"Rainwave",
	"url":"http://stream.gameowl.com:8000/rainwave.ogg",
	"type":"ogg"},
	{"name":"SomaFM",
	"url":"http://streamer-nt-aa06.somafm.com:80/stream/1018",
	"type":"mp3"},
	{"name":"WXOHotcom",
	"url":"http://wxohotcom.de:9113/high.ogg",
	"type":"ogg"},
	{"name":"WMBR-Boston",
	"url":"http://wubr-ogg.streamguys.com:80/wubrlive.ogg",
	"type":"ogg"},
	{"name":"WVCL",
	"url":"http://wuggie.wvcl.com:80/hi.ogg",
	"type":"ogg"},
	{"name":"WCPE-Classical",
	"url":"http://audio.ogg.ibiblio.org:8000/wcpe.ogg",
	"type":"ogg"}
]
</script>
<script>
// Initialization function
function init() {
  // set reference to the audio element
  radioPlayer = document.getElementById('audioPlayer');
}

// set error handler
radioPlayer.onerror = function(evt) {
  switch (radioPlayer.error.code) {
    case radioPlayer.error.MEDIA_ERR_ABORTED:
      alert('Play has been aborted.');
      break;
    case radioPlayer.error.MEDIA_ERR_NETWORK:
      alert('Network error occurred.');
      break;
    case radioPlayer.error.MEDIA_ERR_DECODE:
      alert('Error occurred while decoding stream.');
      break;
    case radioPlayer.error.MEDIA_ERR_SRC_NOT_SUPPORTED:
      alert('Media resource provided is not suitable.');
      break;
    default:
      alert('Unknown error occurred: '+radioPlayer.error.code+'.');
      break;
  }
}

// set listener for durationchange event
radioPlayer.addEventListener('durationchange', StreamPlaying, false);

// set references to elements
radioStatus = document.getElementById('radioStatus');
radioControls = document.getElementById('radioControls');
volumeControl = document.getElementById('volumeControl');
buttonPlayPause = document.getElementById('buttonPlayPause');

// set the default volume
setVolume(0.7);

// load the station list
loadStations();
}

// Load the stations from JSON variable
function loadStations() {

// reference the station list select element
var stationList = document.getElementById('stationlist');

// loop through JSON stations and create list
for(i=0; i<stations.entries.length; i++) {
	// create option with text and value
	var newOption = document.createElement('option');
	newOption.text = stations.entries[i].name + ' (' + stations.entries[i].type + ')';
	newOption.value = i;

	// add the new option to the list
	try {
		stationList.add(newOption, null);
	} catch(ex) {
		// IE only
		stationList.add(newOption);
	}
}
}

// Set the station selected
function setStation() {

  // update status
  radioStatus.innerHTML = 'Buffering...';

  // Set the source and type for the audio element
  var selStationList = document.getElementById('stationlist');
  radioPlayer.src = stations.entries[selStationList.selectedIndex].url;
  radioPlayer.type = 'audio/' + stations.entries[selStationList.selectedIndex].type;

  // display selected to user
  var currentStation = document.getElementById('currentStation');
  currentStation.innerHTML = stations.entries[selStationList.selectedIndex].name;

  // tell audio element to play
  radioPlayer.play();

}

// Stream now playing
function streamPlaying() {

  // update display and show player controls
  radioStatus.innerHTML = 'Now playing...';
  buttonPlayPause.innerHTML = 'Pause';
  radioControls.style.visibility = 'visible';

}

// play / pause functions

// play / pause button click handler
function playPauseClicked() {

  // check if playing or paused
  if (radioPlayer.ended || radioPlayer.paused) {
    // player is paused, now play
    playerPlay();
  } else {
    // player is playing, now pause
    playerPause();
  }

}

// restart play of player
function playerPlay() {

  // update status
  buttonPlayPause.innerHTML = 'Pause';
  radioStatus.innerHTML = 'Now playing...';
  radioPlayer.play();
}

// pause player
function playerPause() {
  // update status
  buttonPlayPause.innerHTML = 'Play';
  radioStatus.innerHTML = 'Paused';

  // pause player
  radioPlayer.pause();
}

// volume control functions
// set the volume
function setVolume(newVolume) {
  // set the volume
  radioPlayer.volume = newVolume;

  // update volume bar size
  wrapper = document.getElementById('volume_background');
  wrapper_width = wrapper.offsetWidth;
  newWidth = wrapper_width*newVolume;

  volume_bar = document.getElementById('volume_bar');
  volume_bar.innerHTML = parseInt(newVolume*100) + '%';
  volume_bar.style.width=newWidth+'px';
}

// handler for clicking of volume bar
function volumeChangeClicked(event) {
  //get the position of the event
  var clientX = event.clientX;
  var offset = clientX - event.currentTarget.offsetLeft;
  var newVolume = offset / event.currentTarget.offsetWidth;
  setVolume(newVolume);
}

// initialize on load
window.addEventListener('load',init,false);
</script>
<style>
```
