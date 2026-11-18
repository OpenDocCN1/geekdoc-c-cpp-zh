Sometimes, however, there is a need to enable easy file sharing between a Docker container and its host machine. It might be convenient to expose log files this way. If it happens in a development environment, it would be convenient to see what is happening inside the container in real-time. Docker has the ability to map portions of the internal file systems of the containers to specific folders on the host OS. There are multiple ways of achieving it, but bind mount is perhaps the most popular technique.

A bind mount is a process of establishing a two-way mapping between a specific file or folder inside a Docker container and an equivalent file or folder on the host machine. Making changes to the mapped content on the host machine makes the same changes happen inside the container. The same is true the other way around.

Now, we will move on to the installation of Docker. The process will vary depending on what operating system you use.

# Installing Docker on Linux

Docker was originally developed for Linux only before it became available on Windows and Mac OS. There are multiple ways of installing it. It can be done purely via a command line interface or via a fully managed Docker Desktop. There are also some differences in installing it depending on the exact Linux distro that is being used.

Because the ways of installing Docker on Linux vary depending on your personal preferences and the distro that you use, the best course of action is to follow the official installation instruction for Linux. This can be found via the following link:

https://docs.docker.com/desktop/install/linux-install/

# Installing Docker on Mac

Mac will also have some variations of installing Docker depending on whether a specific machine uses Intel or Apple Silicon. The most up-to-date installation instruction can be found here:

https://docs.docker.com/desktop/install/mac-install/

# Installing Docker on Windows

Windows installation of Docker Desktop requires Hyper-V, which is only available on 64-bit versions of Windows 10 or 11 Pro, Enterprise, and Education. Therefore, the only way to install Docker on the Home edition of Windows is to do it in a VM.