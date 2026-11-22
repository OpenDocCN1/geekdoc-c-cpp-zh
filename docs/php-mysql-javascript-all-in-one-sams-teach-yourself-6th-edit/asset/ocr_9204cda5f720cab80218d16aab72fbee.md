# # Building PHP on Linux/UNIX with Apache

This section examines one way of installing PHP with Apache on Linux/UNIX. The process is more or less the same for any UNIX-like operating system. Although you might be able to find prebuilt versions of PHP for your system, compiling PHP from source gives you greater control over the features built in to your binary.

To download the PHP distribution files, go to the home of PHP, http://www.php.net/, and follow the link to the Downloads section. Grab the latest version of the source code—for this example, we are using 7.1.6. Your distribution will be named something similar to `php-VERSION.tar.gz`, where `VERSION` is the most recent release number. This archive will be a compressed tar file, so you need to unpack it:

```
gunzip < php-7.1.6.tar.gz | tar xvf -
```

Uncompressing the archive creates a structure of directories, with the top-level directory named `php-VERSION`. Change your current directory to this top-level directory to prepare for configuring the software.

In your distribution directory, you will find a script called `configure`. This script accepts additional information that is provided when the `configure` script is run from the command line. These command-line arguments control the features that PHP supports. This example includes the basic options you need to install PHP with Apache and MySQL support. We discuss some of the available configure options later in the appendix and throughout the book as they become relevant.

```
./configure --prefix=/usr/local/php \
--with-mysql=/usr/local/mysql/bin/mysql_config \
--with-apxs2=/usr/local/apache2/bin/apxs
```

> CAUTION
> If you have installed MySQL or Apache in a different location than the paths indicated in the configuration shown here, ensure that you substitute the appropriate directory paths in the command.
> If you have installed MySQL via the Oracle repositories as described in Appendix B, “Installing and Configuring MySQL,” you will also need to install the `mysql-community-devel` package to make `mysql_config` available.

After the `configure` script is run, you are returned to the prompt. Here's an example:

```
...
creating libtool
appending configuration tag "CXX" to libtool
```