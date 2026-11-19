At this point, you should also download redsn0w, the iOS jailbreaking utility developed by the iPhone Dev Team. The redsn0w application bundle includes a plist file with the decryption keys for all previously released iOS firmware images, which the build scripts will use to automatically decrypt the kernel and ramdisk. A little later, you will also use redsn0w to boot the custom diskdsk. You need to download redsn0w and create a symbolic link to its Keys.plist file in the current directory, as shown here:

```
$ curl -L0 https://sites.google.com/a/iphone-dev.com/files/home/
redsn0w_mac_0.9.10b5.zip
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
100 14.8M  100 14.8M    0     0   1375k      0  0:00:11  0:00:11 --:--:--  1606k
$ unzip redsn0w_mac_0.9.10b5.zip
Archive:  redsn0w_mac_0.9.10b5.zip
 creating: redsn0w_mac_0.9.10b5/
 inflating: redsn0w_mac_0.9.10b5/boot-ipt4g.command
 inflating: redsn0w_mac_0.9.10b5/credits.txt
 inflating: redsn0w_mac_0.9.10b5/License.txt
 inflating: redsn0w_mac_0.9.10b5/README.txt
 creating: redsn0w_mac_0.9.10b5/redsn0w.app/
 creating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/
 creating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/Info.plist
 creating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/bs.tar.gz
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/bootlogo.png
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/bootlogo2.png
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/Cydia.tar.gz
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/Keys.plist
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/progress_logo.png
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/rd.tar
 extracting: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/redsn0w
 extracting: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/PkgInfo
 creating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/Resources/
 inflating: redsn0w_mac_0.9.10b5/redsn0w.app/Contents/Resources/redsn0w.icns
$ ln -s redsn0w_mac_0.9.10b5/redsn0w.app/Contents/MacOS/keys.plist .
```

Now, you need an iOS firmware update software archive (IPSW) to use as a template for the forensics ramdisk. You should use the most recent version of iOS 5 for the best results. The custom ramdisk is backward compatible and can be used on devices running previous releases of iOS 4 or 5. If you are building the ramdisk on a machine that was used to upgrade the firmware on an iOS device, the IPSW will have been downloaded and stored in your home directory. Otherwise, you can find the URL for every known IPSW in the Keys.plist file from redsn0w. Make sure that you are using the IPSW for the hardware model with which you intend to use the forensics ramdisk. You should copy the IPSW into the current directory, as shown in the following code (the command shown assumes that you are building the forensics ramdisk for an iPod Touch 4G). The