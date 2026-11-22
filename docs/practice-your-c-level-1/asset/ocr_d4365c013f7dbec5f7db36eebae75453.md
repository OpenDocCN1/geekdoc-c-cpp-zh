+   2. Volume label
+   3. Total drive size
+   4. Available free space
+   5. Drive format
+   6. Drive type
+   7. Root directory of the drive

```
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DriveInfo[] drivelist = DriveInfo.GetDrives();
            int numberOfDrives = drivelist.Length;
            int index = numberOfDrives;
            Console.WriteLine("The number of drives in this computer is={0}\n", numberOfDrives);
            if (index > 0)
            {
                while (index > 0)
                {
                    index--;
                    Console.WriteLine("Drive name : {0}", drivelist[index].Name);
                    if (drivelist[index].IsReady)
                    {
                        Console.WriteLine("\tVolume Label : {0}", drivelist[index].VolumeLabel);
                        Console.WriteLine("\tTotal Drive Size (bytes) : {0}", drivelist[index].TotalSize);
                        Console.WriteLine("\tTotal Free Space (bytes) : {0}", drivelist[index].TotalFreeSpace);
                        Console.WriteLine("\tAvail. Free Space to current user: {0}", drivelist[index].AvailableFreeSpace);
                        Console.WriteLine("\tDrive Format : {0}", drivelist[index].DriveFormat);
                        Console.WriteLine("\tDrive Type : {0}", drivelist[index].DriveType);
                        Console.WriteLine("\tRoot Directory : {0}", drivelist[index].RootDirectory);
                    }
                    else
                        Console.WriteLine("The drive is not ready for reading of its data");
                }
            }
            else
                Console.WriteLine("There are no drives in this computer");
            Console.ReadKey();
        }
    }
}
```

| 4. Put a USB stick (thumb drive) into the computer and run the solution to the preceding excercise again. What is the Drive Type indicated for a USB stick? | Removable |
|---|---|
| Environment Class | |
| 5. Print the string which represents the major, minor, build and revision numbers of the .NET CLR that you are running on at present. using System; | |