Bandwidth-intensive applications would become too expensive to own due to data charges. Alternatively, their usage will be reduced since users would only operate them when connected to a free network, for example, when they are on their home Wi-Fi network. Bandwidth-intensive applications that are too expensive to own are more likely to be uninstalled by the end users.

# 12.1 PRELOADING

Preloading is the approach of downloading the major part of data needed for running any application at the time when the application is downloaded and installed on the device. Many networked multiuser computer games used this approach to give an exciting visual interface to users while the game operated over relatively slow dial-up links. The icons, images, and other objects in applications that could add to the bandwidth consumption were downloaded at the installation time. When the game would invoked, only relatively small amount of data needed status change notifications, for example, position updates of different users in a simulated game world, needed to be exchanged. This reduced the amount of bandwidth needed by the applications while decreasing the delay that was involved in synchronizing the status of the games between different users.

The same technique can be used in modern applications, including but not limited to modern games. The bulk of information needed by the application can be downloaded at the installation time of the application, while only periodic small pieces of information needed by the application are exchanged with the server over the network.

In many mobile devices, such complete installation of the application may not be possible because of the limited resources available on the mobile device. In those cases, some of the other techniques described in this chapter would need to be used.

# 12.2 COMMUNICATION CLUSTERING

Communication clustering was discussed in the previous chapter as a technique that makes an application more power efficient. In addition to that aspect, clustering together of different network communication in one big batch has the potential advantage of making the application more bandwidth efficient.

The bandwidth efficiency arises from the fact that all network communication is associated with an overhead in terms of bytes that are exchanged. In any communication exchange, some amount of data is exchanged by the