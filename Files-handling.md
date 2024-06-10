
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

2. File 
It provides static methods to create, copy, delete, move and open a single file and contributes to the creation of FiileStream objects.

This example shows how to use the static File class to check if a file exists and accordingly create a new file and write to it.
``` c# 
using System;
using System.IO;

class Test
{
    public static void Main()
    {
        string path = "MyTest.txt";
        if (!File.Exists(path))
        {
            // Create a file to write to.
            using (StreamWriter sw = File.CreateText(path))
            {
                sw.WriteLine("Hello");
                sw.WriteLine("And");
                sw.WriteLine("Welcome");
            }
        }

        // Open the file to read from.
        using (StreamReader sr = File.OpenText(path))
        {
            string s;
            while ((s = sr.ReadLine()) != null)
            {
                Console.WriteLine(s);
            }
        }
    }
}
```
Note: use the File class for common operations like copy, move, rename, create open, delete and append to a single file at a time, it can also be used to set attributes [here](https://learn.microsoft.com/es-es/dotnet/api/system.io.file?view=net-8.0)



3. FileStream

Provides a Stream for a file, this allows synchronous and asynchronous read and write operations
Inglés

The example shows how to use FileStream to perform various operations on a text file: create the file, write to it, and then read its contents.

```c#
using System;
using System.IO;
using System.Text;

 class Test
{

    public static void Main()
    {
        string path = "./FileStream/FileStream.txt";

        // Delete the file if it exists.
        if (File.Exists(path))
        {
            File.Delete(path);
        }

        //Create the file.
        using (FileStream fs = File.Create(path))
        {
            AddText(fs, "This is some text");
            AddText(fs, "This is some more text,");
            AddText(fs, "\r\nand this is on a new line");
            AddText(fs, "\r\n\r\nThe following is a subset of characters:\r\n");

            for (int i=1;i < 120;i++)
            {
                AddText(fs, Convert.ToChar(i).ToString());
            }
        }

        //Open the stream and read it back.
        using (FileStream fs = File.OpenRead(path))
        {
            byte[] b = new byte[1024];
            UTF8Encoding temp = new UTF8Encoding(true);
            int readLen;
            while ((readLen = fs.Read(b,0,b.Length)) > 0)
            {
                Console.WriteLine(temp.GetString(b,0,readLen));
            }
        }
    }


    private static void AddText(FileStream fs, string value)
    {
        byte[] info = new UTF8Encoding(true).GetBytes(value);
        fs.Write(info, 0, info.Length);
    }
}
``` 
You use it to Read and Write Bytes: FileStream allows reading and writing of individual bytes, which is useful for manipulating binary files or working with data at a very detailed level

[examples](https://github.com/armandonum/FileHandlingIn_C-)



