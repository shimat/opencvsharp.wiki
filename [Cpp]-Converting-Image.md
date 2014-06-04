### Mat -> Bitmap
```c#
Mat mat = new Mat("foobar.jpg", LoadMode.Color);

Bitmap bitmap = OpenCvSharp.Extensions.BitmapConverter.ToBitmap(mat);
```

### Bitmap -> Mat
```c#
Bitmap bitmap = new Bitmap("foobar.jpg");

Mat mat = OpenCvSharp.Extensions.BitmapConverter.ToMat(bitmap);
```