# Preparing to Build Apache

You can specify which features the resulting binary will have by using the configure script in the top-level distribution directory. By default, Apache is compiled with a set of standard modules compiled statically and is installed in the /usr/local/apache2 directory. If you are happy with these settings, you can issue the following command to configure Apache:

```
./configure
```

However, in preparation for the PHP installation in Appendix D, "Installing and Configuring PHP," you need to make sure that mod_so is compiled into Apache. This module, named for the UNIX shared object (*.so) format, enables the use of dynamic modules such as PHP with Apache. To configure Apache to install itself in a specific location (in this case, /usr/local/apache2/) and to enable the use of mod_so, issue the following command:

```
./configure --prefix=/usr/local/apache2 --enable-so
```

The purpose of the configure script is to find out everything related to finding libraries, compile-time options, platform-specific differences, and so on, and to create a set of special files called makefiles. Makefiles contain instructions to perform different tasks, called targets, such as building Apache. The make utility reads these files and carries out the targets' tasks. If everything goes well, after executing configure, you will see a set of messages related to the different checks just performed and will return to the prompt:

```
...
configure ok
creating test/Makefile
config.status: creating docs/conf/httpd.conf
...
config.status: executing default commands
$
```

If the configure script fails, warnings appear, alerting you to track down additional software that must be installed, such as compilers and libraries. After you install any missing software, you can try the configure command again, after deleting the config.log and config.status files from the top-level directory.

# CAUTION

If the configuration process ends with a warning that you do not have APR installed, go to http:// apr.apache.org/ and download both the APR and APR-util packages, and unpack them in the srclib subdirectory of your httpd-VERSION source directory. Once they are installed, rerun the configure command.

Similarly, if the configuration process ends with a warning that you do not have PCRE installed, go to http://www.pcre.org/ and download the files and install PCRE on your system according to the instructions found at the website. Once PCRE is installed, rerun the configure command.

Both of these requirements are changes in the requirements for the Apache 2.4.x installation process, different from the Apache 2.2.x process.