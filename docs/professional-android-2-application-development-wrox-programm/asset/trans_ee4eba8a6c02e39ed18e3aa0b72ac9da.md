

- 记录。
- 结束录制。

有关 MediaRecorder 状态机的更详细、更彻底的描述，请参阅 Android 开发者网站 http://developer.android.com/reference/android/media/MediaRecorder.html

录制完媒体后，在 MediaRecorder 对象上调用 release 以释放相关资源。

```
mediaRecorder.release();
```

## 配置和控制视频录制

如上述状态模型所述，在录制前，您必须按顺序指定输入源、输出格式、音频和视频编码器以及输出文件。

setAudioSource 和 setVideoSource 方法允许您指定 MediaRecorder.AudioSource 或 MediaRecorder.VideoSource 静态常量，分别定义音频和视频源。

选择输入源后，使用 setOutputFormat 方法指定 MediaRecorder.OutputFormat 常量来选择输出格式。

使用 set[audio/video]Encoder 方法从 MediaRecorder.[Audio/Video]Encoder 类中指定音频或视频编码器常量。如有需要，可在此设置帧率或视频输出尺寸。

最后，在调用 prepare 之前，使用 setOutputFile 方法指定用于存储录制媒体的文件。

清单 11-9 演示了如何配置 MediaRecorder 以使用默认格式和编码器，从麦克风和摄像头录制音频和视频到 SD 卡上的文件。

![](img/5eb9f29342b60beb1c2227e9ed685767_406_0.png)

### 清单 11-9：配置媒体录制器

```
MediaRecorder mediaRecorder = new MediaRecorder();
// Configure the input sources
mediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
mediaRecorder.setVideoSource(MediaRecorder.VideoSource.CAMERA);
// Set the output format
mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.DEFAULT);
// Specify the audio and video encoding
mediaRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.DEFAULT);
mediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.DEFAULT);
// Specify the output file
mediaRecorder.setOutputFile("/sdcard/myoutputfile.mp4");
// Prepare to record
mediaRecorder.prepare();
```

### 预览视频录制

录制视频时，通常被认为是良好做法的是实时显示传入视频源的预览。使用 setPreviewDisplay 方法，您可以分配一个 Surface 来实时显示视频流。

这与本章前面使用 MediaPlayer 播放视频时的方式大致相同。

首先创建一个新的 Activity，其 UI 中包含 SurfaceView 控件，并实现 SurfaceHolder.Callback 接口。

创建 SurfaceHolder 后，如清单 11-10 所示，使用 setPreviewDisplay 方法将其分配给 MediaRecorder。

一旦调用 prepare，实时视频预览流就会开始显示。

![](img/5eb9f29342b60beb1c2227e9ed685767_407_0.png)

### 清单 11-10：预览视频录制

```
public class MyActivity extends Activity implements SurfaceHolder.Callback
{
private MediaRecorder mediaRecorder;

@Override
public void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.main);

SurfaceView surface = (SurfaceView) findViewById(R.id.surface);
SurfaceHolder holder = surface.getHolder();
holder.addCallback(this);
holder.setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);
holder.setFixedSize(400, 300);
}

public void surfaceCreated(SurfaceHolder holder) {
    if (mediaRecorder == null) {
        try {
            mediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
            mediaRecorder.setVideoSource(MediaRecorder.VideoSource.CAMERA);

            mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.DEFAULT);

            mediaRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.DEFAULT);
            mediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.DEFAULT);

            mediaRecorder.setOutputFile("/sdcard/myoutputfile.mp4");

            mediaRecorder.setPreviewDisplay(holder.getSurface());
            mediaRecorder.prepare();
        } catch (IllegalArgumentException e) {
            Log.d("MEDIA_PLAYER", e.getMessage());
        } catch (IllegalStateException e) {
            Log.d("MEDIA_PLAYER", e.getMessage());
        } catch (IOException e) {
            Log.d("MEDIA_PLAYER", e.getMessage());
        }
    }
}

public void surfaceDestroyed(SurfaceHolder holder) {
    mediaRecorder.release();
}

public void surfaceChanged(SurfaceHolder holder,
    int format, int width, int height) { }
```

## 使用相机和拍照

数码相机（尤其是手机内置相机）的普及导致其价格下降，同时尺寸也大幅缩小。如今，要找到一部没有相机的手机都变得困难，Android 设备当然也不例外。

G1 于 2008 年发布，配备 320 万像素摄像头。如今，多款设备配备 500 万像素摄像头，其中一款机型甚至拥有 810 万像素传感器。

以下部分将演示您可用于在应用中控制相机并拍照的机制。

### 使用 Intent 拍照

使用设备相机拍照的最简单方法是，在传递给 startActivityForResult 的 Intent 中使用 ACTION_IMAGE_CAPTURE MediaStore 静态常量。

```
startActivityForResult(new Intent(MediaStore.ACTION_IMAGE_CAPTURE),
    TAKE_PICTURE);
```

这将启动相机 Activity，允许用户手动修改图像设置，并使您无需重写整个相机应用。

图像捕获操作支持两种模式：缩略图和全尺寸图像。

- 缩略图 默认情况下，图像捕获操作拍摄的照片会在 onActivityResult 返回的 Intent 参数的 data 额外数据中返回一个缩略图 Bitmap。如清单 11-11 所示，在 Intent 参数上调用 getParcelableExtra 并指定额外数据名称 data，以将位图作为 Bitmap 返回。

- 全尺寸图像 如果在启动 Intent 中使用 MediaStore.EXTRA_OUTPUT 额外数据指定输出 URI，则相机拍摄的全尺寸图像将保存到指定位置。在这种情况下，Activity 结果回调中不会返回缩略图，且结果 Intent 数据将为 null。

清单 11-11 演示了如何使用 Intent 通过图像捕获操作捕获缩略图或全尺寸图像。

![](img/5eb9f29342b60beb1c2227e9ed685767_409_0.png)

### 清单 11-11：使用 Intent 拍照

```
private static int TAKE_PICTURE = 1;
private Uri outputFileUri;

private void getThumbnailPicture() {
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    startActivityForResult(intent, TAKE_PICTURE);
}

private void saveFullImage() {
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    File file = new File(Environment.getExternalStorageDirectory(),
        "test.jpg");
    outputFileUri = Uri.fromFile(file);
    intent.putExtra(MediaStore.EXTRA_OUTPUT, outputFileUri);
    startActivityForResult(intent, TAKE_PICTURE);
}

@Override
protected void onActivityResult(int requestCode,
    int resultCode, Intent data) {
    if (requestCode == TAKE_PICTURE) {
        Uri imageUri = null;
        // Check if the result includes a thumbnail Bitmap
        // (data == null) {
        if (data.hasExtra("data")) {
            Bitmap thumbnail = data.getParcelableExtra("data");
            // TODO Do something with the thumbnail
        }
    }
    else {
```

