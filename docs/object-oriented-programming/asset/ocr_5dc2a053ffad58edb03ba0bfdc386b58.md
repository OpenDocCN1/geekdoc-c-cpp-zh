| Method | Description |
| :--- | :--- |
| AppletContext getAppletContext() | Returns an applet's context. |
| String getAppletInfo() | Returns information, such as copyright and version of an applet. |
| AudioClip getAudioClip(URL url) | Returns the AudioClip object specified by the URL argument. |
| AudioClip getAudioClip(URL url, String name) | Returns the AudioClip object specified by the URL and name arguments. |
| URL getCodeBase() | Returns the base URL. |
| URL getDocumentBase() | Returns the document URL. |
| Image getImage(URL url) | Returns an image that can be painted on the screen using the URL argument. |
| Image getImage(URL url, String name) | Returns an image that can be painted on the screen using the URL and name argument. |
| Locale getLocale() | Returns a locale for an applet. |
| String getParameter(String name) | Returns value of the name parameter in the HTML tag. |
| String[] getParameterInfo() | Returns information about an applet parameters. |
| void init() | Called by the browser or appletviewer to initialize an applet. |
| boolean isActive() | Determines whether current applet is active or not. |
| static AudioClip newAudioClip(URL url) | Returns an audio clip from the given URL. |
| void play(URL url) | Plays the audio clip at the specified absolute URL. |
| void play(URL url, String name) | Plays an audio clip at the specified absolute URL and location of the audio clip. |
| void resize(Dimension d) | Resizes an applet by using the object of the Dimension class. |
| void resize(int width, int height) | Resizes an applet using width and height parameter. |
| void setStub(AppletStub stub) | Sets an applet's stub using reference of the AppletStub interface. |
| void showStatus(String msg) | Displays a message (contained in msg) in the status window of an applet. |
| void start() | Invokes by Web browser or appletviewer to execute an applet. |
| void stop() | Invokes by Web browser or appletviewer to stop an applet. |