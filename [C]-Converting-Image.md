BitmapConverter and WriteableBitmapConverter provide image converting methods. 

### Requirements
1. Add a reference to OpenCvSharp.Extensions.dll. 
2. Write the code below:
```c#
using OpenCvSharp.Extensions;
```

### IplImage ⇔ Bitmap (GDI+)
```c#
// using OpenCvSharp.Extensions;

IplImage ipl = new IplImage("foo.png", LoadMode.Color);

Bitmap bitmap = BitmapConverter.ToBitmap(ipl);
// Bitmap bitmap = ipl.ToBitmap();

IplImage ipl2 = BitmapConverter.ToIplImage(bitmap);
```

### IplImage ⇔ WriteableBitmap (WPF)
```c#
// using OpenCvSharp.Extensions;

IplImage ipl = new IplImage("foo.png", LoadMode.Color);

WriteableBitmap wb = WriteableBitmapConverter.ToWriteableBitmap(ipl, PixelFormats.Bgr24);
//WriteableBitmap wb = ipl.ToWriteableBitmap(PixelFormats.Bgr24);

IplImage ipl2 = WriteableBitmapConverter.ToIplImage(wb);
//IplImage ipl2 = wb.ToIplImage();
```
