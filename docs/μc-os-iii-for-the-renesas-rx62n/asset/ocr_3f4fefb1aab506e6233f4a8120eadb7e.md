Examples of audio files are provided with this example project under the following folder:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\Resources\Audio Files\
```

Some of the files cannot be played because their format is not supported by the application. The target application can be extended to support additional audio formats but, this is left as an exercise for the reader.

To upload the files onto the SD card, the command-line TFTP application is executed on the PC. The TFTP command-line application is available on Windows XP. For Windows 7, the application must be “Turned On” by selecting TFTP on Programs and Features found in the control-panel. The command-line syntax for TFTP is as follows:

```
TFTP -i [Host] [{GET | PUT}] [Source] \Music\[Destination]
```

For this example, the option “-i” should always be specified as transfers are going to be in binary format. Additionally, the destination should always be prefixed with “\Music\” to indicate the directory the audio player expects audio files to be uploaded to. No other folder is searched for audio files, including any sub-folder “\Music\” may contain. Therefore, files uploaded to different locations are not going to be visible by the audio player.

For example, if the file to upload to the demonstration board is called “hours.wav” and the demonstration board IP address is 192.168.1.45, the command line to enter (all on one line) is the following:

```
TFTP -i 192.168.1.45 PUT
C:\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\Resources\Audio Files\horns.wav
\Music\horns.wav
```