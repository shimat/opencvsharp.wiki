### Slow
```c#
IplImage img = new IplImage("baz.png", LoadMode.Color);

for (int y = 0; y < img.Height; y++) {
    for (int x = 0; x < img.Width; x++) {
        CvColor c = img[y, x];
        img[y, x] = new CvColor() {
            B = (byte)Math.Round(c.B * 0.7 + 10),
            G = (byte)Math.Round(c.G * 1.0),
            R = (byte)Math.Round(c.R * 0.0),
        };
    }
}
```

### Fast (unsafe)
```c#
IplImage img = new IplImage("baz.png", LoadMode.Color);

unsafe {
    byte* ptr = (byte*)img.ImageData;
    for (int y = 0; y < img.Height; y++) {
        for (int x = 0; x < img.Width; x++) {
            int offset = (img.WidthStep * y) + (x * 3);
            byte b = ptr[offset + 0];    // B
            byte g = ptr[offset + 1];    // G
            byte r = ptr[offset + 2];    // R
            ptr[offset + 0] = r;
            ptr[offset + 1] = g;
            ptr[offset + 2] = b;
        }
    }
}
```

### Marshal.ReadByte/WriteByte
```c#
IplImage img = new IplImage("baz.png", LoadMode.Color);
IntPtr ptr = img.ImageData;

for (int x = 0; x < image.Width; x++) {
    for (int y = 0; y < image.Height; y++) {
        int offset = (image.WidthStep * y) + (x * 3);
        byte b = Marshal.ReadByte(ptr, offset + 0);    // B
        byte g = Marshal.ReadByte(ptr, offset + 1);    // G
        byte r = Marshal.ReadByte(ptr, offset + 2);    // R
        Marshal.WriteByte(ptr, offset, r);
        Marshal.WriteByte(ptr, offset, g);
        Marshal.WriteByte(ptr, offset, b);
    }
}
```