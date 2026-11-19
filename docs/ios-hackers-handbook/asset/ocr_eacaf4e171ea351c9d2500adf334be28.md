# # Obtaining and Extracting Baseband Firmware

Upgrades of the baseband firmware are performed during the normal iOS upgrade/restore process. For older iPhones, up to the 3GS as well as the iPad 1, this firmware is contained in the ramdisk image. To extract it, you need to decrypt this image, mount it, and copy the firmware image from /usr/local/standalone/firmware. To extract the iPhone 2G baseband firmware ICE04.05.04_G.fls from the decrypted iOS 3.1.3 update, you can use the following sequence of steps once you have planetbeing's wonderful xpwntool installed (you can download it from https://github.com/planetbeing/xpwntool).

```
$ wget -q http://appldnld.apple.com.edgesuite.net/content.info.apple.com/iPhone/061-7481.20100202.atorot/iPhone1,1_3.1.3_7E18_Restore.ipsw
$ unzip iPhone1,3_1_3_3_7E18_Restore.ipsw 018-6488-015.dmg
Archive:  iPhone1,1_3.1.3_7E18_Restore.ipsw
  inflating: 018-6494-014.dmg
$ xpwntool 018-6494-014.dmg restore.dmg -k 7029389c2dadaaaidle51bf579493824 -iv 25e713dd563badeb0460ff1a64fee
$ open restore.dmg
$ cp /Volumes/ramdisk/usr/local/standalone/firmware/ICE04_05_04_G.fls .
$ hdiutil eject /Volumes/ramdisk
```

> **NOTE** The keys used as arguments to xpwntool in the above can be found on the iPhone Wiki (http://theiphonewiki.com/wiki/index.php?title=VFDecrypt_Keys).

For newer iPhones and the iPad 2, the baseband firmware can be directly extracted from the IPSW using unzip. In Listing 11.1, the ICE3 firmware is the version running on the X-Gold 61x in the iPhone 4, and the Trek file is used to upgrade the firmware running on the MDM6610 in the iPhone 4S.

# ## Listing 11.1 Baseband firmwares contained in the iPhone 4S 5.0.1 update

```
$ unzip -l iPhone4,1_5.0.1_9A406_Restore.ipsw Firmware/(IP)*+bbfw
Archive:  iPhone4_1_5.0.1_9A406_Restore.ipsw
  Length      Date    Time    Name
--------  ---------- -----   ----
3815153   12-04-11 02:07   Firmware/ICE3_04.11.08_BOOT_02.13_Release.bbfw
11154725  12-04-11 02:07   Firmware/Trek-1.0.14_Release.bbfw
--------          -------
14969878          2 files
```

The .bbfw files themselves are ZIP archives as well and contain the actual baseband firmware together with a number of loaders:

```
$ unzip -l ICE3_04.11.08_BOOT_02.13_Release.bbfw
Archive:  ICE3_04.11.08_BOOT_02.13_Release.bbfw
  Length     Date   Time    Name
--------    ----   ----    ----
72568   01-13-11 04:14   psi_ram.fls
```