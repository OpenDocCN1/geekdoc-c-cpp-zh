
need to be root to perform the install step, but that should not be necessary for any configuration or compilation steps.

If you are installing from source on Unix, several of the packages discussed here are configured with the configure utility, which makes it easy to set up and build software on a variety of systems. If a build fails, you might need to rerun configure with options different from those you originally specified. Before doing so, you should prevent configure from picking up information that it saved from the previous time you ran it. Clean out the stored configuration like this:

```
make distclean
```

Or like this:

```
rm config.cache
make clean
```

## Subscribing to Mailing Lists for Help

When you install a package, it's a good idea to subscribe to the general discussion list for that package so that you can ask questions and receive helpful answers. If you install development releases, you definitely should join and read the mailing list associated with the software to stay abreast of bug reports and fixes. If you don't want all the traffic from a general discussion list, you can subscribe to the announcement list so that you receive notices of new releases. Instructions for subscribing to mailing lists and using them are provided in the Introduction. The Web sites for each package also provide subscription information.

## A.3 Choosing a Version of MySQL

Distributions are available for several MySQL release series. Generally, you should use the highest-numbered version available in the series you want to use. Currently, stable releases are being produced in the 5.0 series and development releases come from 5.1 and up. This book uses MySQL 5.0 as its baseline but covers features available in the 5.1 and early 6.0 releases.

Normally, I recommend that you use a stable release and not a development release, so my recommendation for most readers is to use MySQL 5.0. If you want to experiment with newer features such as the event scheduler, use MySQL 5.1 or later. (As I write, stable releases will soon be available for 5.1, at which point you can choose either 5.0 or 5.1 without using a development release.)

## A.4 Installing MySQL on Unix

MySQL distributions for Unix are available in binary (pre-built) and source formats. Binary distributions are easier to install, but you must accept the installation layout and configuration defaults that are built into the distribution. Source distributions are more difficult to install because you must compile the software, but you also get more control over configuration parameters. For example, you can compile the distribution to include only the storage engines and character sets that you want, and you can install the software wherever you like.

In the instructions here, I cover how to install MySQL on Unix for the following distribution types:

- tar file binary distributions
- RPM packages on Linux
- tar file source distributions

However, you should be aware that there are other installation methods for MySQL, such as by using a DMG disk image on Mac OS X, a FreeBSD port, a Gentoo Linux ebuild, or apt-get on Debian Linux. If you're using a Unix or Unix-like system that has its own packaging system, you might want to use that for installing MySQL instead of the instructions here. (If so, you should still take a look at the instructions in Section A.4.3, "Post-Installation Steps," after performing the initial installation.)

MySQL distributions contain one or more of the following components:

- The mysqld server
- Client programs (mysql, mysqladmin, and so forth)
- Client programming support (C libraries and header files)
- Language support
- Documentation
- The benchmark database

Source and binary distributions contain all of these components. Individual RPM packages contain only some of them, so you might need to install multiple RPMs to get everything you need.

If you plan to connect to a server that's running on another machine, you don't need to install a server. But you should always install client software so that you can connect to whichever server you use. Also, the C client library is required for writing programs using any API that incorporates that library. For example, you'll need it for DBI if you plan to write MySQL-based Perl scripts.

Installing MySQL on Unix involves the following steps:

1. If you are going to install a server, create a login account for the user and group that you'll use for running it. (This is for a first-time installation only, not for an upgrade to a newer version.) On Linux, installing a server RPM automatically causes the login account to be created if necessary.
2. Obtain and unpack any distributions you want to install. If you are using a source distribution, compile it and install it.
3. Run the mysql_install_db script to initialize the data directory and grant tables. (This is for a first-time installation only, not for an upgrade to a newer version.) Some distribution types run mysql_install_db for you when you install them. This includes server RPM packages on Linux and DMG packages on Mac OS X.
4. Start the server.
5. Read Chapter 12, “General MySQL Administration,” to become familiar with general administrative procedures. In particular, you should read the sections on server startup and shutdown and on running the server using an unprivileged user account.

### A.4.1 Creating a Login Account for the MySQL User

This step is necessary only for a first-time installation, and only if you’re going to run a MySQL server. You can skip it for an upgrade or if you’re installing MySQL client software only.

The MySQL server can be run as any Unix user on your system, but for security and administrative reasons, you should not run the server as root. I recommend that you create a separate account to use for MySQL administration and that you run the server as that user. That way, you can log in as that user and have full privileges in the data directory for performing maintenance and troubleshooting. For additional discussion on the benefits of using an account other than root for MySQL, see Section 12.2.1.1, “Running the Server Using an Unprivileged Login Account.”

Procedures for creating user accounts vary from system to system. Consult your local documentation for specific details. (If you use RPM packages, the server RPM installation procedure creates a login account for a user named mysql automatically for you.)

This book uses mysql for both the Unix user and group names of the MySQL administrative account. If you plan to install MySQL only for your own use, you can run it from your own account, in which case you’ll use your own login and group names wherever you see mysql for a user or group name in this book.

Before you create an account to use for running MySQL, check first to see whether your system already has one. Many Unix systems include a mysql user and group among the set of standard accounts. For example, current versions of Mac OS X include a mysql account (which satisfies the assumption made by Mac OS X DMG packages that a login account named mysql already exists).

### A.4.2 Obtaining and Installing a MySQL Distribution on Unix

The following sections describe how to install MySQL using different types of distributions. The instructions use version to stand for the MySQL version number, platform to stand for the type of system on which you’re installing it, and cpu to indicate the processor type or types for which the distribution was built. These values are used in distribution filenames so that distributions can be identified easily and distinguished from one another. A version number is something like 5.0.56, 5.1.24-rc, or 6.0.5-alpha. Platform/CPU names look like solaris10-sparc for a system running Solaris 10 on SPARC hardware or linux-i686 for a system running Linux on Intel hardware.

### A.4.2.1 Installing a tar File Binary Distribution

tar file binary distribution files have names such as `mysql-version-platform-cpu.tar.gz`. Obtain the distribution file for the version and platform you want and put it in the directory under which you want to install MySQL (for example, /usr/local/).

Unpack the distribution using one of the following commands (use the second command if your version of tar doesn't understand the z option):

```
% tar zxf mysql-version-platform-cpu.tar.gz
% gunzip < mysql-version-platform-cpu.tar.gz | tar xf -
```

Unpacking a distribution file creates a directory named `mysql-version-platform-cpu` that contains the distribution's contents. To make it easier to refer to this directory, create a symbolic link to it named `mysql`:

```
% ln -s mysql-version-platform-cpu mysql
```

After creating the link, you can refer to the installation directory as /usr/local/mysql (assuming that you installed MySQL under /usr/local).

Now proceed to Section A.4.3, "Post-Installation Steps."

### A.4.2.2 Installing an RPM Distribution

RPM packages are available for installing MySQL on RPM-based Linux systems. The following list describes some of the more commonly used packages. In the package file names, version stands for the MySQL version number, platform stands for the target system type (or glibc23 for generic packages that should work on any Linux distribution that supports glibc 2.3), and cpu indicates the processor type or types for which the distribution was built.

- MySQL-server-version-platform-cpu.rpm
  The server software.
- MySQL-client-version-platform-cpu.rpm
  The client programs. If you install MySQL from RPM packages, you should always install the client package.
- MySQL-embedded-version-platform-cpu.rpm
  The embedded server, libmysqlclient. (Available for MySQL 5.1 and up.)
- MySQL-devel-version-platform-cpu.rpm
  Development support (client libraries and header files) for writing client programs. You'll need this RPM if you want to write your own C programs or Perl DBI scripts for accessing MySQL databases. MySQL APIs for other languages might depend on these client libraries and header files as well.
- MySQL-shared-version-platform-cpu.rpm
