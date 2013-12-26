### IplImage ⇔ Bitmap (GDI+)
```c#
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
