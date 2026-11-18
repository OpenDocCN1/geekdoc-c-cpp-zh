

| 值 | 常量名称 | 描述 |
| :--- | :--- | :--- |
| 0 | UNKNOWN_ERROR | 发生未知错误。 |
| 1 | INVALID_ARGUMENT_ERROR | 使用 sendMessage 方法时传递了无效参数。 |
| 3 | TIMEOUT_ERROR | 发送消息的请求超时。 |
| 4 | PENDING_OPERATION_ERROR | 浏览器正在等待回调。 |
| 5 | IO_ERROR | 通信发生错误。 |
| 6 | NOT_SUPPORTED_ERROR | 不支持 sendMessage 方法。 |
| 20 | PERMISSION_DENIED_ERROR | 用户或浏览器未授权该方法调用。 |
| 30 | MESSAGE_SIZE_EXCEEDED | 该消息类型超出了消息方案限制。 |

**Tip**

预计浏览器代理将实现 sendMessage 方法以支持 URI 功能，从而启用多个收件人等功能。如果是这样，那么只需用逗号分隔号码（例如 "sms:+17705551212,+18025551212..."），就可以轻松地向多个 SMS 收件人发送消息。

## 网络信息 API

确定浏览器的连接速度对于限制数据和功能以提供更好的用户体验非常重要。网络信息 API 旨在公开一个简单的 type 属性，用于指示设备当前的连接类型。基于此值，页面可以更改其行为以适应可用数据管道的大小和速度。连接类型的值可以是以下之一：unknown、ethernet、wifi、2g、3g、4g 和 none。提供了一个名为 Connection 的新接口，它具有一个相关属性：type。因此，要获取当前连接类型，可以使用以下内容：

```
var connectionType = navigator.connection.type;
```

了解连接类型后，您可以在完整版和轻量版样式表之间动态切换，或更改页面上的逻辑，以便在较慢的连接下仅检索部分结果。

除了 Connection 接口之外，还有两个新事件：online 和 offline。这些事件与 window 对象绑定，可用于在触发 online 时检查连接类型的变化，或在设备离线时处理设备。

> Tip
> 当用户更改连接类型时，online 事件可能会被多次发送。您的代码应经过精简，以尽量减少在此事件上运行的功能，因为该事件可能会根据快速的连接类型切换而重复发送。

## 电池状态事件

电池状态事件允许您捕获与设备电池状态相关的事件。在电池状态事件规范中，有两种可能的状态更改会触发事件。第一种状态更改是在设备插入电源或从电源拔出时触发的。第二个事件表示电池电量电平变化了 1% 或更多。在任何一种情况下，都会分发电池状态事件。然后事件将具有可用的属性：isPlugged（布尔值）和 level（浮点数，范围从 0 到 100，其中 100 表示电池已充满电）。如果 level 为 null，则浏览器无法报告电池电量。

要注册处理电池状态事件，可使用 onbatterystatus 属性和 batterystatus 事件。以下任一示例均有效：

```
window.addEventListener('batterystatus', function (event) {
    alert(event.level);
} )
```

```
window.onbatterystatus = function (event) {
    alert(event.level);
}
```

在任何一种情况下，当前电池电量都会提醒用户。如果您希望在插入状态更改时提醒用户，则可以使用 event.isPlugged 来检索设备是否插入的布尔值。

> Note
> 如果浏览器无法确定当前电池电量（介于 0 到 100 之间，包含 0 和 100），则将 null 值分配给 level 属性。

## HTML 媒体捕获

HTML 媒体捕获旨在指示浏览器代理基于文件输入元素的新参数和属性启动媒体捕获工具。通过提供关于文件输入应接受哪些信息类型以及建议使用什么来“捕获”输入的信息，浏览器代理可以启动适当的设备捕获机制。捕获可以采用视频、音频或图片的形式，因为这些都是通常在带有摄像头和麦克风的设备（如智能手机、平板电脑和笔记本电脑）上可用的媒体形式。

通常，文件输入元素会打开文件浏览窗口以选择要提交的适当文件。HTML 媒体捕获使用文件输入的 accept 属性来推荐合适的文件选择器，例如用于接受图像的相机。以下是可用的三个不同的 accept 属性值：

- image/*：用于接受来自相机或用户图片库的图像
- audio/*：用于通过设备麦克风录制来接受音频输入
- video/*：用于接受通过设备摄像头和麦克风录制的视频文件

可以添加一个附加属性来建议浏览器应使用什么方法来捕获输入。capture 属性可以采用以下四个值之一：camera、camcorder、microphone 或 filesystem。如果未提供 capture 属性，则默认值为 filesystem。因此，用于从麦克风捕获音频的示例文件输入元素如下：

```
<input type="file" accept="audio/*" capture="microphone">
```

通过 accept 和 capture 属性，您将能够以一些有趣的方式使用设备麦克风和摄像头。已经有团队正在努力使用 HTML 媒体捕获和其他 HTML5 技术（如 WebSocket）在设备之间实现全双工音频/视频呼叫的流式传输。

## 中级配方：

## 使用文件输入捕获图片

在本示例中，您将在文件输入元素上使用 accept 和 capture 属性，以便浏览器启动设备的内置相机拍照屏幕，让用户拍照，然后将图片返回到页面。将图片文件返回到页面后，HTML 媒体捕获将获取该文件并将其加载到一个新的图片元素中，该元素将被缩放为缩略图并添加到页面。要创建清单 15.2 中的代码，请执行以下步骤：

- 1. 创建一个带有文件输入元素和 thumbs div 的空白 HTML 页面。
- 2. 向页面添加脚本标签和 handleCapture 函数，该函数处理通过文件输入的 onchange 方法传递的文件。

**Note**

编写时，此示例在运行 Android 3.0 及更高版本（支持 HTML 媒体捕获）的设备上运行。因此，本示例的屏幕截图来自 Android 平板电脑。

## 清单 15.2 捕获相机图像

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>15.2 HTML Media Capture</title>
</script>
<script>
// Function to handle the HTML media capture of a file
function handleCapture(files) {
    // Set the image matching pattern
    var imageType = /image.*/;
    // We expect only one picture at a time but loop through any files provided
    // (var i = 0; i < files.length; i++) {
    // Retrieve the file from those passed in
    var file = files[i];
    // Check if the file is an image type
    // (file.type.match(imageType)) {
    // Create our new image element
    var newImg = document.createElement('img');
    newImg.classList.add('obj');
    newImg.file = file;
    newImg.style.maxHeight = '100px';
    newImg.style.maxWidth = '100px';
    // Append the new image element to the thumbnails area
    var thumbnails = document.getElementById('thumbnails');
    preview.appendChild(newImg);
    // Load the image element with the contents of the file
    var reader = new FileReader();
    reader.onload = (function(aImg) {
        return function(e) { aImg.src = e.target.result; };
    })(newImg);
    reader.readAsDataURL(file);
    }
}
```

