### Mat -> Bitmap
```c#
Mat mat = new Mat("foobar.jpg", LoadMode.Color);

Bitmap bitmap = BitmapConverter2.ToBitmap(mat);
```

### Bitmap -> Mat
```c#
Bitmap bitmap = new Bitmap("foobar.jpg");

Mat mat= BitmapConverter2.ToMat(bitmap);
```