# Table 15.1 Important android.content.Context File Management Methods

| Method | Purpose |
| :--- | :--- |
| Context.deleteFile() | Deletes a private application file by name. Note: You can also use the File class methods. |
| Context.fileList() | Gets a list of all files in the files subdirectory. |
| Context.getCacheDir() | Retrieves the application cache subdirectory. |
| Context.getDir() | Creates or retrieves an application subdirectory by name. |
| Context.getExternalCacheDir() | Retrieves the cache subdirectory on the external file system (API Level 8). |
| Context.getExternalCacheDirs() | Retrieves the cache subdirectories of the external file system from the emulated external partition of the internal storage device and from the external storage of the removable storage device (API Level 19). |
| Context.getExternalFilesDir() | Retrieves the files subdirectory on the external file system (API Level 8). |
| Context.getExternalFilesDirs() | Retrieves the files subdirectories of the external file system from the emulated external partition of the internal storage device and from the external storage of the removable storage device (API Level 19). |
| Context.getFilesDir() | Retrieves the application files subdirectory. |
| Context.getFileStreamPath() | Returns the absolute file path to the application files subdirectory. |
| Context.getNoBackupFilesDir() | Retrieves the application files subdirectory and files placed here will not be included for backup with Backup Manager (API 21). |
| Context.openFileInput() | Opens a private application file for reading. |
| Context.openFileOutput() | Opens a private application file for writing. |

# Creating and Writing to Files in the Default Application Directory

Android applications that require only the occasional file to be created should rely upon the helpful Context class method called openFileOutput(). Use this method to create files in the default location under the application data directory:

```
/data/data/<package name>/files/
```

For example, the following code snippet creates and opens a file called Filename.txt. We write a single line of text to the file and then close the file:

```
import java.io.FileOutputStream;
...
FileOutputStream fos;
```