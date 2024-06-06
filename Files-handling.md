
## what are files?
They are a collection of data that is stored on a disk with a name and a directory path.
Files contain input and output streams, for reading and writing data
## ¿how to read a file in C#?
* System.IO
the [System.IO](https://learn.microsoft.com/es-es/dotnet/api/system.io?view=net-8.0) namespace has several classes and types thet allow you to read and write to files.
### some classes:
1. BinaryReader
Reads primitive data types as binary values ​​in a specific encoding

The following example shows how to store and retrieve application settings in a file

```c#
using System;
using System.IO;
using System.Text;

class ConsoleApplication
{
    const string fileName = "./BynariReader/AppSettings.dat";

    static void Main()
    {
        WriteDefaultValues();
        DisplayValues();
    }

    public static void WriteDefaultValues()
    {
        using (var stream = File.Open(fileName, FileMode.Create))
        {
            using (var writer = new BinaryWriter(stream, Encoding.UTF8, false))
            {
                writer.Write(1.250F);
                writer.Write(@"c:\Temp");
                writer.Write(10);
                writer.Write(true);
            }
        }
    }

    public static void DisplayValues()
    {
        float aspectRatio;
        string tempDirectory;
        int autoSaveTime;
        bool showStatusBar;

        if (File.Exists(fileName))
        {
            using (var stream = File.Open(fileName, FileMode.Open))
            {
                using (var reader = new BinaryReader(stream, Encoding.UTF8, false))
                {
                    aspectRatio = reader.ReadSingle();
                    tempDirectory = reader.ReadString();
                    autoSaveTime = reader.ReadInt32();
                    showStatusBar = reader.ReadBoolean();
                }
            }

            Console.WriteLine("Aspect ratio set to: " + aspectRatio);
            Console.WriteLine("Temp directory is: " + tempDirectory);
            Console.WriteLine("Auto save time set to: " + autoSaveTime);
            Console.WriteLine("Show status bar: " + showStatusBar);
        }
    }
} 
```