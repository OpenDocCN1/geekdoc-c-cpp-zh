# Generating files

```
configure: creating ./config.status
creating main/internal_functions.c
creating main/internal_functions_cli.c
```

```
+--------------------------------------------------------------------+
| License:
|
| This software is subject to the PHP License, available in this
| distribution in the file LICENSE. By continuing this installation
| process, you are bound by the terms of this license agreement.
| If you do not agree with the terms of this license, you must abort
| the installation process at this point.
+
+--------------------------------------------------------------------+
```

Thank you for using PHP.

```
config.status: creating php7.spec
config.status: creating main/build-defs.h
config.status: creating scripts/phpize
config.status: creating scripts/man1/phpize.1
config.status: creating scripts/php-config
config.status: creating scripts/man1/php-config.1
config.status: creating sapi/cli/php.1
config.status: creating sapi/cgi/php-cgi.1
config.status: creating ext/phar/phar.1
config.status: creating ext/phar/phar.phar.1
config.status: creating main/php_config.h
config.status: executing default commands
$
```

# CAUTION

If the configure script fails and returns the error
xml2-config not found. Please check your libxml2 installation.

then you can install it using your system's package manager. Users of Debian/Ubuntu-based systems should run the command sudo apt-get install libxml2-dev, and Red Hat/CentOS users should run sudo yum install libxml2-devel.

From the prompt, issue the make command:

```
make
```

The command will then compile the PHP source code and return you to your prompt:

```
...
Generating phar.php
Generating phar.phar
```