### Preparation
The input must be an 8-bit single-channel image.
```c#
IplImage src = new IplImage("foo.png", LoadMode.Color);
IplImage binary = new IplImage(imgSrc.Size, BitDepth.U8, 1);

Cv.CvtColor(src, binary, ColorConversion.BgrToGray);
Cv.Threshold(binary, binary, 100, 255, ThresholdType.Binary);
```

### Getting each blob
```c#
CvBlobs blobs = new CvBlobs();
blobs.Label(imgBinary);

foreach (KeyValuePair<int, CvBlob> item in blobs)
{
    int label = item.Key;
    CvBlob blob = item.Value;
    ...
}
```

### Rendering blob extraction result (for debugging)
```c#
IplImage render = new IplImage(src.Size, BitDepth.U8, 3))
blobs.RenderBlobs(src, render);
```