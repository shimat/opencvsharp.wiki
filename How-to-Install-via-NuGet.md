日本語が読める方は、以下をどうぞ。
* http://schima.hatenablog.com/entry/2013/12/15/110513

### Nuget Packages
* **x64** - https://www.nuget.org/packages/OpenCvSharp-x64/
* **x86** - https://www.nuget.org/packages/OpenCvSharp-x86/

The NuGet packages contain all native OpenCV libraries. You do not need to install OpenCV in advance.

### Creating Visual Studio Project
Start Visual Studio (2012 or later). Create a new Console Application project. 

### Installing OpenCvSharp via Nuget
Open the **NuGet Package Manager** and search '_OpenCvSharp_'.

![NuGet Package Manager](https://raw.github.com/shimat/opencvsharp/master/web/img/how-to-install-via-nuget/nuget_package_manager.png)

You can also use the **Package Manager Console**. Type in the following command.

**x64**
```
PM> Install-Package OpenCvSharp-x64 
```
**x86**
```
PM> Install-Package OpenCvSharp-x86
```

### Execution
Type in the following code to Program.cs and execute. 
```c#
using System;
using OpenCvSharp;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            using (var img = new IplImage(@"C:\Lenna.png"))
            {
                Cv.SetImageROI(img, new CvRect(200, 200, 180, 200));
                Cv.Not(img, img);
                Cv.ResetImageROI(img);
                using (new CvWindow(img))
                {
                    Cv.WaitKey();
                }
            }
        }
    }
}
```
![NuGet Package Manager](https://raw.github.com/shimat/opencvsharp/master/web/img/how-to-install-via-nuget/lenna_inverse_face.png)