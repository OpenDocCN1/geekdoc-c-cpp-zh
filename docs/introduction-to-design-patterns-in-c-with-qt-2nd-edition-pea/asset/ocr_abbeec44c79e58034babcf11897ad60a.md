readers and writers for many popular playlist formats. If you want to reuse this library instead of Phonon, a better starting point is the demos/player example from Qt Mobility. Some parts of Qt Mobility only work on mobile devices such as phones, but Qt MultiMediaKit runs on all platforms.

Qt MultiMediaKit is still under development, but it is planned to replace Phonon in future versions of Qt.

As of Qt 4.6, there is a library, called libqtmultimedia, that is included in the Qt installation. This contains a subset of libqtmultimediakit, the library previously mentioned. As of Qt 4.7, this library does not include M3u playlist classes and certain other classes you might want for your media player.

# ## 23.1 Phonon/MultiMediaKit Setup

The first step is to ensure that you have a version of Qt built with Phonon (or Mobility’s MultiMediaKit) and that the correct codecs are available on your system to play MP3 files. If you are currently able to play MP3 files on your computer, you are all set. Otherwise, as of Qt 4.7, the Qt SDK provides ready-built binaries of both libraries for most platforms, and they seem to work quite well.

Build and run the starting point example program that you have chosen to ensure that your Qt installation is properly set up for this project.

If you cannot play media of your desired format, see the “Installing Phonon” documentation.3

# ## 23.2 Playlist

+   1. Take your starting point example and make it possible to **load**, **save**, and **clear** the current playlist. The model for a playlist should be stored in a class derived (directly or indirectly) from QAbstractItemModel, called PlayListModel. The PlayListModel should provide a model for MetaDataValue (or similar) instances. Instead of using a QTableWidget, as the Qt Phonon example does, extend a QTableView and call it PlayListView.