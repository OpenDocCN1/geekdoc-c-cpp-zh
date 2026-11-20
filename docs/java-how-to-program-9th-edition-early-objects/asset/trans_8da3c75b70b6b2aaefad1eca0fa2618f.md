

- 可拖动的小应用程序（p. 974）可以通过按住 Alt 键并用鼠标拖动小应用程序，将其拖出浏览器窗口。然后小应用程序将继续执行，即使浏览器已关闭。当小应用程序在浏览器外执行时，单击其关闭框会导致小应用程序移回浏览器窗口（如果浏览器仍然打开），否则终止。

## Section 24.3 Animating a Series of Images

- FileOpenService 的 openMultiFileDialog 方法（p. 978）显示一个文件选择对话框，允许用户一次选择多个文件。FileOpenService 方法 openMultiFileDialog 接受与方法 openFileDialog 相同的参数，但返回一个表示用户所选文件集合的 FileContents 对象数组。

- Timer 对象在固定的毫秒间隔生成 ActionEvents（Timer）。Timer 构造函数接收以毫秒为单位的延迟和一个 ActionListener。Timer 方法 start（p. 979）启动 Timer。方法 stop 表示 Timer 应停止生成事件。方法 restart（p. 979）表示 Timer 应重新开始生成事件。

- ImageIcon 方法 paintIcon（p. 979）显示 ImageIcon 的图像。其四个参数分别是：将显示图像的 Component 的引用、用于呈现图像的 Graphics 对象的引用、图像左上角的 x 坐标以及图像左上角的 y 坐标。

## Section 24.4 Image Maps

- 图像映射（image map）是一种带有热区（p. 982）的图像，用户可以单击这些热区来完成任务，例如将不同的网页加载到浏览器中。

## Section 24.5 Loading and Playing Audio Clips

- Applet 方法 play（p. 985）有两种形式：

```
public void play( URL location, String soundFileName );
public void play( URL urlDocument );
```

一种版本从 location 加载存储在 soundFileName 中的音频剪辑（p. 985）并播放声音。另一种版本接受一个包含位置和音频剪辑文件名的 URL。

- Applet 方法 getDocumentBase 指示加载小应用程序的 HTML 文件的位置。方法 getCodeBase（p. 985）指示小应用程序的 .class 文件所在位置。

- 播放音频剪辑的声音引擎（p. 985）支持多种音频文件格式，包括 Sun Audio 文件格式（.au 扩展名）、Windows Wave 文件格式（.wav 扩展名）、Macintosh AIFF 文件格式（.aif 或 .aiff 扩展名）以及 Musical Instrument Digital Interface（MIDI）文件格式（.mid 或 .rmi 扩展名）。Java Media Framework（JMF；p. 969）支持其他格式。

- Applet 方法 getAudioClip（p. 985）有两种形式，接受与 play 方法相同的参数。方法 getAudioClip 返回对 AudioClip（p. 985）的引用。AudioClip 有三个方法——play、loop 和 stop。方法 play 播放一次音频剪辑（p. 985）。方法 loop（p. 985）连续循环音频剪辑。方法 stop 终止当前正在播放的音频剪辑。

## Section 24.6 Playing Video and Other Media with Java Media Framework

- 包 javax.media 及其子包包含 Java Media Framework 类。

- 类 Manager（p. 988）声明用于访问系统资源以播放和操作媒体的方法。

- 类 File 的方法 toURI（p. 992）返回指向系统上 File 的 URI。

## Self-Review Exercises

### 24.1 Fill in the blanks in each of the following statements:

- a) Graphics 方法 ______ 在小应用程序上显示图像。
- b) Java 提供了在小应用程序中播放声音的两种机制——Applet 的 play 方法和 ______ 接口的 play 方法。
- c) ______ 是一种带有热区的图像，用户可以单击这些热区来完成任务，例如加载网页。
- d) 类 ImageIcon 的方法 ______ 显示 ImageIcon 的图像。
- e) Java 支持多种图像格式，包括 ______、______ 和 ______。
- f) JNLP ______ 类的静态 lookup 方法获取对 FileOpenService 的引用。

### 24.2 Determine whether each of the following statements is true or false. If false, explain why.

- a) 通过类 Applet 的 play 方法播放声音后，该声音会被标记为垃圾回收。
- b) 类 ImageIcon 提供构造函数，允许 ImageIcon 对象仅使用本地计算机上的图像进行初始化。
- c) 类 AudioClip 的方法 play 会连续循环音频剪辑。
- d) Java Image I/O API 用于向 Java 应用程序添加 3D 图形。
- e) Applet 方法 getDocumentBase 作为类 URL 的对象，返回调用小应用程序的 HTML 文件在 Internet 上的位置。
- f) FileOpenService 方法 openFileDialog 和 openMultiFileDialog 分别返回一个 FileContents 对象和一个 FileContents 对象数组。

## Answers to Self-Review Exercises

24.1 a) drawImage。b) AudioClip。c) 图像映射。d) paintIcon。e) 图形交换格式 (GIF)、联合图像专家组 (JPEG)、可移植网络图形 (PNG)。f) ServiceManager。

24.2 a) 正确。b) 错误。ImageIcon 也可以从 Internet 加载图像。c) 错误。类 AudioClip 的方法 play 播放一次音频剪辑。类 AudioClip 的方法 loop 连续循环音频剪辑。d) 错误。Java 3D API 用于创建和修改 3D 图形。Java Image I/O API 用于从文件读取图像并将图像输出到文件。e) 正确。f) 正确。

## Exercises

### 24.3 (“Browser-Friendly” Animation) Describe how to make an animation “browser friendly.”

### 24.4 (Audio Clip) Describe the Java methods for playing and manipulating audio clips.

### 24.5 (Image Maps) Explain how image maps are used. List several examples of their use.

### 24.6 (Randomly Erasing an Image) Suppose an image is displayed in a rectangular screen area. One way to erase the image is simply to set every pixel to the same color immediately, but the visual effect is dull. Write a Java program that displays an image, then erases it by using random-number generation to select individual pixels to erase. After most of the image is erased, erase all the remaining pixels at once. You can draw individual pixels as a line that starts and ends at the same coordinates. You might try several variants of this problem. For example, you might display lines randomly or display shapes randomly to erase regions of the screen.

### 24.7 (Text Flasher) Create a Java program that repeatedly flashes text on the screen. Do this by alternating the text with a plain background-color image. Allow the user to control the “blink speed” and the background color or pattern. You’ll need to use methods getDelay and setDelay of class Timer. These methods are used to retrieve and set the interval in milliseconds between ActionEvents, respectively.

### 24.8 (Image Flasher) Create a Java program that repeatedly flashes an image on the screen. Do this by alternating the image with a plain background-color image.

### 24.9 (Digital Clock) Implement a program that displays a digital clock on the screen.

### 24.10 (Calling Attention to an Image) If you want to emphasize an image, you might place a row of simulated light bulbs around it. You can let the light bulbs flash in unison or fire on and off in sequence one after the other.

### 24.11 (Image Zooming) Create a program that enables you to zoom in on or out from an image.

### 24.12 (LoadImageAndScale Modification) Modify applet LoadImageAndScale [Fig. 24.1] to provide a second button that enables the user to choose a new image. The button's event handler should use the JNLP FileOpenService to display an Open dialog, so that the user can select a new image.

### 24.13 (Image Viewer) Using the JNLP techniques you learned in Sections 24.2–24.3, create an image viewer application that enables the user to select a group of images to display. The application should display a JList containing the names of the selected files. You can obtain the name of the file represented by a FileContents object by calling its getName method. When the user clicks the name of an image in the JList, the application should display the image in the window.

## Special Section: Challenging Multimedia Projects

The preceding exercises are keyed to the text and designed to test your understanding of fundamental multimedia concepts. This section includes a collection of advanced multimedia projects. You should find these problems challenging, yet entertaining. The problems vary in difficulty. Some require an hour or two of program writing and implementation. Others are useful for lab assignments that might require two or three weeks of study and implementation. Some are challenging term projects. [Note to Instructors: Solutions are not provided for these exercises.]

### 24.14 (Animation) Create a general-purpose Java animation program. It should allow the user to specify the sequence of frames to be displayed, the speed at which the images are displayed, audios to be played while the animation is running and so on.

### 24.15 (Limericks) Modify the limerick-writing program you wrote in Exercise 16.6 to sing the limericks your program creates.

### 24.16 (Random Iterating Transition) This provides a nice visual effect. If you're displaying one image in a given area on the screen and you'd like to transition to another image in the same area, store the new screen image in an off-screen buffer and randomly copy pixels from it to the display area, overlaying the pixels already at those locations. When the vast majority of the pixels have been copied, copy the entire new image to the display area to be sure you're displaying the complete new image. To implement this program, you may need to use the PixelGrabber and MemoryImageSource classes (see the Java API documentation for descriptions of these classes). You might try several variants of this problem. For example, select all the pixels in a randomly chosen straight line or shape in the new image and overlay them above the corresponding positions of the old image.

### 24.17 (Background Audio) Add background audio to one of your favorite applications by using the loop method of class AudioClip to play the sound in the background while you interact with your application in the normal way.

### 24.18 (Scrolling Marquee Sign) Create a program that scrolls dotted characters from right to left (or from left to right if that is appropriate for your language) across a marquee-like display sign. As an option, display the text in a continuous loop, so that after the text disappears at one end, it reappears at the other.

