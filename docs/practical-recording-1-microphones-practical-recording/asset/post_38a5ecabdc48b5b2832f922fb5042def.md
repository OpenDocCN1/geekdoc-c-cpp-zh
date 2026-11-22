

500MHz models. And only by the time the third-generation 667MHz and 800MHz models hit the shelves did Apple include audio inputs; the earlier models offered only audio outputs.

## Power Mac G3/G4

Since the release of the original beige G3 Macs, many generations of G3 and G4 desktops have come and gone. Since the older G3s are capable of just 450MHz at best, if you're scouring the second-hand market you're best off holding out for a G4. And if you can find one with dual processors, so much the better as, unlike its various Classic predecessors, Mac OS X is automatically able to take advantage of the second processor.

Predictably, desktop models that were originally conceived as professional rather than consumer machines offer the best and most diverse expansion capabilities. All are equipped with PCI slots, which can be filled with audio-interface cards, and practically all can be upgraded with larger hard disks, CD/DVD writers, more RAM and even faster processors. You might even consider replacing the internal cooling fans with quieter models, as many Power Macs frankly make far too much noise.

## 3 THE SOFTWARE

Now that you have some idea of the fundamental principles behind modern Macintoshes and the hardware they use, it's time to consider the software they employ for making music. This chapter introduces the various types of application used in the production of music and gives a brief description of the best in each case.

Mac OS X is still a very new system, so there aren't yet as many applications available for it as there are for Mac Classic, although most of the market-leading programs have been released in OS X versions. Thankfully, the fog is also beginning to lift around the various interfaces offered by the system, and it's finally starting to become clear which interfaces are being supported by which software houses.

### Audio And MIDI Under Mac OS X Interfaces And Drivers

Music software on the Mac makes use of various interfaces and types of driver architecture for two fundamental purposes: to transfer audio data to and from the audio hardware or MIDI data to and from a connected MIDI device, and to allow different programs to work together, exchanging audio data and other information. Therefore, before diving into the various types of application that are available for music production, here's a quick look at this framework of interfaces and drivers.

### Core MIDI

Core MIDI is Mac OS X's own driver architecture for the management and use of MIDI devices. If you want to use an interface with MIDI inputs and outputs under Mac OS X, it must have a Core MIDI driver; there's no other option. Once installed, the Core MIDI driver of a device is managed by the operating system and is therefore available to all programs. This management of MIDI devices and their drivers from a central location makes it possible for several applications to receive data from, and send data to, the same interface simultaneously.

If you want to see which Core MIDI drivers are installed on your system, simply double click the hard-disk icon in the Library -> Audio -> MIDI Drivers folder.

### Core Audio

Core Audio is the driver architecture for interfacing with audio hardware in Mac OS X, addressing the audio outputs and inputs (if present) supplied with your Mac and any optional hardware you might have installed. Usually, such hardware will be delivered with a Core Audio driver that has to be installed before the hardware can be used, although most hardware is already directly supported by Mac OS X and so no additional driver installation is required.

Since Core Audio drivers are also managed by the operating system, several programs can access the inputs and outputs of your audio hardware simultaneously, with the audio data streams of the programs managed by the driver where appropriate.

### ASIO

Under Mac OS 9 and Windows, ASIO drivers are often used for the integration of additional audio hardware. Originally developed by Steinberg, the ASIO driver architecture enables the use of multichannel audio hardware, as well as reducing latency.

Under Mac OS X, ASIO drivers aren't strictly necessary, since with Core Audio the operating system already offers a driver architecture suitable for professional music production. Even so, Steinberg software also supports ASIO under Mac OS X, which means that there are now two competing standards. Since Core Audio is Apple's own solution, it ought logically to be the one best adopted to Mac OS X, so unless both survive, it should be the one that prevails.

### Audio Units

The most important software applications for music production are generally designed to integrate software modules (often designed by third parties) that take care of special functions or extend the capabilities of the program in other ways. Such modules are known as plug-ins, and they might take the form of instruments or effects designed to be integrated into larger programs.

Here, too, standards are necessary to ensure that the software of different suppliers works together flawlessly, and for this reason Apple has developed a new plug-in interface for Mac OS X called Audio Unit. This interface allows compatible plug-ins to be installed at the system level, making them available to all applications that support the standard.

Apple's plug-in architecture is both modern and flexible, but it must nonetheless contend with the disadvantages of being both new and confined to the Macintosh platform. Just like the Core Audio drivers for audio hardware, plug-ins designed to the Audio Units standard are unknown in the world of Windows, which means that any manufacturers intending to support them will have to do rather more than just tweak the Windows versions of their software. Nonetheless, the new Apple interface has already won the support of all the major plug-in suppliers.

### VST

As well as defending its ASIO driver architecture, Steinberg is also standing by its VST plug-in interface, perhaps because it's a cross-platform standard and well established under both Windows and Mac OS 9. It's also supported by many of the major music applications, and there are a multitude of VST effects and instrument plug-ins that can be ported easily from one platform to the other.

This means that, just as with Core Audio and ASIO, there are now two competing standards under Mac OS X: Audio Unit and VST. Of course, if both standards were supported by all the major applications, there would be no problem, but sadly this is not the case, as we shall see shortly.

### ReWire

The ReWire software interface was developed by the Swedish firm Propellerhead Software, developers of Reason. Rather than a plug-in architecture in any simple sense of the term, ReWire is designed to allow two otherwise independent programs to run in tandem.

The ReWire link allows up to 64 audio channels to be transmitted from a ReWire slave to a ReWire master, with both applications running in perfect sync. With this kind of setup, if you start one program, the other starts simultaneously, while if you repeat a passage in one application, the equivalent passage in the other will also be repeated. The audio output comes from the ReWire master, so the output of the ReWire slave is normally fed into the master computer's mixer application.

### System Settings For Audio

Since the release of Jaguar (Mac OS X version 10.2), the audio settings for the Mac operating system are located in two different places. One is the Sound panel of the System Preferences dialog, from which you can select an audio input, the audio output and an alert tone, as well as make a few basic adjustments.

![](img/6b59f69654272becace5a03e9e78e6a7_47_0.png)

The Input page of the Sound panel

The available options for changing the audio input will depend on the model of Mac you're using, ranging from the integrated microphone of the Power Books to the mini-jack inputs offered by other models and any additional hardware you might have installed. Whichever model you're using, however, the level of the input signal should be set as high as possible to obtain the optimum audio resolution from the A/D converter without causing distortion.

![](img/6b59f69654272becace5a03e9e78e6a7_48_0.png)

### The system-volume slider

Under certain circumstances, it's also possible to choose from several different output options, although of course if your Mac is equipped with nothing more than the integrated audio output, this will be the only option displayed. The output volume can be set using the main volume slider, which can also be displayed in the Menu bar.

The first page of the Sound dialog box contains setting for alert noises, which are something like start-up noises and, as such, are anathema to anyone trying to make music on the Mac. Here you have the opportunity to turn down the volume of your alert noise or even assign it to a separate output. In fact, you're best off turning your alert noise down or even off entirely, along with all other sound effects, and activating visual effects via the Hearing page of the Universal Access panel in the System Preferences.

If you've connected the audio output to your hi-fi using a suitable lead (stereo mini jack at one end and dual RCAs at the other), you should ideally ensure that the computer's output level is about the same as

![](img/6b59f69654272becace5a03e9e78e6a7_48_1.png)

The Sound Effects page of the Sound panel contains functions allowing you to turn the user-interface effects down or off

that of your CD player or cassette deck or whatever else you've connected to the hi-fi amp. This will save you having to rush to the amp in order to adjust the volume whenever you change from one sound source to another.

### The Audio MIDI Setup Utility

This little application is located in the Utilities sub-folder of the Applications folder. Essentially, it offers you the possibility of making more far-reaching adjustments to your computer's audio settings. The dialog box has two tabs, labelled 'Audio Devices' and 'MIDI Devices'.

![](img/6b59f69654272becace5a03e9e78e6a7_48_2.png)

The Audio MIDI Setup utility is used for setting the parameters of the hardware used with your system

