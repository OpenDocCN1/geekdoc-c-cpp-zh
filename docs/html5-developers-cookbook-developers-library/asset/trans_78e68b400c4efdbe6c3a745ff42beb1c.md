

## 高级配方：使用 readAsText 解析 CSV 文件

到现在，你应该对 FileReader 接口在客户端浏览器中处理文件所带来的前景感到兴奋了。这种方法可以将原本在服务器端处理的有问题操作转移到客户端。典型的此类数据就是导入逗号分隔值（CSV）格式的数据文档等文件。通常，文件会被上传到服务器，然后立即或按计划解析，随后导入数据库以供网站或应用程序使用。这个过程最终可能会消耗宝贵的服务器周期。

在本配方中，我们将展示使用 HTML5 中的 readAsText 方法提供的一种替代方案。本配方将允许用户选择本地 CSV 文件。随后，文件将在客户端浏览器中被读取和解析，显示行和字段。不过请注意，本配方中的 CSV 解析逻辑并不涉及 CSV 结构的复杂细节。网上有多个地方可以找到用于 CSV 文件的强大解析算法。本配方更多是为了展示使用 FileReader 和 readAsText 方法的流程。解析后，字段可以放入 JSON 字符串，并通过 Ajax Web 服务调用发送到服务器进行处理。

除了新方法 readAsText 之外，本配方还将使用 FileReader 上名为 abort 的函数。此方法允许脚本或用户中止读取过程。当 abort 方法被调用并成功时，FileReader 会抛出 ABORT_ERR 以验证中止已发生。FileReader 有五个可能因读取文件或提供的 Blob 出现问题而抛出的错误，如表 14.3 所示。

表 14.3 可能的 FileReader 错误

| 错误常量 | 值 | 说明 |
|---|---|---|
| NOT_FOUND_ERR | 1 | 当要读取的文件未找到时抛出错误。 |
| SECURITY_ERR | 2 | 当读取过程中文件可能已更改、文件被判定为不安全，或对文件进行了过多读取时抛出错误。 |
| ABORT_ERR | 3 | 当调用 abort 方法时抛出错误。 |
| NOT_READABLE_ERR | 4 | 文件无法读取。通常，这是因为文件权限问题。 |
| ENCODING_ERR | 5 | 当 readAsDataURL 的结果不是数据 URL 形式时抛出错误。这不适用于以文本形式读取文件时的编码问题。 |

在本配方中，你将探索 FileReader 提供的最后一个事件处理程序之一，onprogress。onprogress 事件处理程序提供读取文件进度的通知，并可用于向用户显示状态。onprogress 事件处理程序包含三个属性：lengthComputable、loaded 和 total。lengthComputable 属性是一个布尔标志，用于标记 loaded 和 total 属性是否可用。loaded 属性是迄今读入内存的字节数，而 total 是要读取的总字节数。通过将 progress.loaded 除以 progress.total，你可以提供一个可显示给用户的完成百分比。在本配方中，随着文件被读入内存，页面将显示一个指示状态的进度条。不过请注意，progress 事件取决于每个浏览器对 FileReader 接口的实现，因此无法保证事件何时或触发频率如何。以下步骤将创建清单 14.4 中的代码。

- 1. 创建一个空白 HTML 页面，包含清单 14.4 中所示的 HTML body 和 style 标签，包括文件选择、取消按钮、文件信息部分和文件输出 div。
- 2. 添加 style 标签以及各个类的样式，包括隐藏取消按钮。
- 3. 添加 script 标签和对名为 textReader 的 FileReader 实例的全局引用。这将是用于读取所选 CSV 文件的 FileReader 实例。
- 4. 添加 addEventListener load 行和 init 函数，用于注册 textReader 事件的函数。
- 5. 添加相应的事件函数：onErrorHandler、updateProgress、onAbortHandler、onloadStartHandler 和 onloadHandler。
- 6. 添加 cancelFileReader 函数，以允许访问者中止读取过程。
- 7. 添加 handleFile 函数，该函数通过 readAsText FileReader 方法开始对所选文件的读取过程。

### 清单 14.4 显示 CSV 文件的内容

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>14.4 Basic File API</title>
<style>
#fileInfo {
border: 1px solid #000;
-moz-border-radius: 5px;
-webkit-border-radius: 5px;
border-radius: 5px;
padding: 5px;
visibility:hidden;
}
#progHolder {
    float:right;
    width:200px;
    height:30px;
    border:solid;
    border-width:1px;
    background-color:#999;
    text-align:center;
}
#progMeter {
    width:0px;
    height:30px;
    background-color:#99F;
}
#btnCancel {
    visibility:hidden;
}
</style>

<script>
// set up a filereader
var textReader = new FileReader();

function init() {
    // set up our filereader handlers
    textReader.onerror     = onErrorHandler;
    textReader.onprogress  = updateProgress;
    textReader.onabort     = onAbortHandler;
    textReader.onloadstart = onLoadStartHandler;
    textReader.onload      = onloadHandler;
}

// handle the selected file
function handleFile(inputFile) {

    // the csv mime type for regular expression
    var csvMimeType = /text\/csv/;

    // reference our selected file
    var file = inputFile.files[0];

    // verify that the file is a csv file
    if (file.type.match(csvMimeType)) {

// make the file info section visible
var fileInfo = document.getElementById('fileInfo');
fileInfo.style.visibility = 'visible';

// kick off the reader to read the csv file
textReader.readAsText(file);

// set our file info - the filereader is asynchronous
// so this will display
var output = 'File attributes:<br>';
output += 'name: ' + file.name + '<br>';
output += 'type: ' + file.type + '<br>';
output += 'size: ' + (file.size/1024).toFixed(2) + ' KB<br>';
output += 'last modified date: ' + file.lastModifiedDate;

// display the file attributes
var fileAttributes = document.getElementById('fileAttributes');
fileAttributes.innerHTML = output;

} else {

// inform user that the file is not a csv
alert(file.name + ' is not a CSV file.');

}

// cancel filereader function
function cancelFileReader() {

// tell the filereader to abort
textReader.abort();

}

// triggered filereader onloadstart handler
function onLoadStartHandler(evt) {

// get our local element references
var btnCancel = document.getElementById('btnCancel');
var progMeter = document.getElementById('progMeter');
var fileoutput = document.getElementById('fileoutput');

// reset our cancel button, progress meter, and file output
btnCancel.style.visibility = 'visible';
progMeter.style.width = '0%';
progMeter.innerHTML = 'loading....';
fileoutput.innerHTML = '';
}

// triggered filereader onload handler
function onloadHandler(evt) {

// set our progress meter to 100% and hide the cancel button
var progMeter = document.getElementById('progMeter');
var btnCancel = document.getElementById('btnCancel');
progMeter.style.width = '100%';
progMeter.innerHTML = 'loaded';
btnCancel.style.visibility = 'hidden';

// split the file into an array for processing
var fileArr = evt.target.result.split('\n');

// process each row and set to rows in a table
// this is a simplistic processing for csv and
// does not handle differences in csv format
var strDiv = '<table>';
for (var i=0; i<fileArr.length; i++) {
    strDiv += ' <tr>';
    var fileline = fileArr[i].split(',');
    for (var j=0; j<fileline.length; j++) {
        strDiv += ' <td>'+fileline[j].trim()+'</td>';
    }
    strDiv += ' </tr>';
}
strDiv += ' </table>';

// set our output
var fileoutput = document.getElementById('fileoutput');
fileoutput.innerHTML = strDiv;
}

// progress handler for the filereader
function updateProgress(evt) {

// reference to our progress meter
var progMeter = document.getElementById('progMeter');

// compute and display the progress
if (evt.lengthComputable) {
    var loaded = Math.round((evt.loaded / evt.total)*100);
    if (loaded < 100) {
        progMeter.style.width = loaded + '%';
    } else {
        progMeter.style.width = '100%';
    }
}
}
</script>
```

