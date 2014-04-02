This page shows methods for accessing Mat's pixel.

### Get<T>/Set<T> (slow)
```c#
Mat mat = new Mat("lenna.png", LoadMode.Color);

for (int y = 0; y < mat.Height; y++)
{
    for (int x = 0; x < mat.Width; x++)
    {
        Vec3b color = mat.Get<Vec3b>(y, x);
        byte temp = color.Item0;
        color.Item0 = color.Item2; // B <- R
        color.Item2 = temp;        // R <- B
        mat.Set<Vec3b>(y, x, color);
    }
}
```

### GenericIndexer<T> (reasonably fast)
```c#
Mat mat = new Mat("lenna.png", LoadMode.Color);

var indexer = mat.GetGenericIndexer<Vec3b>();
for (int y = 0; y < mat.Height; y++)
{
    for (int x = 0; x < mat.Width; x++)
    {
        Vec3b color = indexer[y, x];
        byte temp = color.Item0;
        color.Item0 = color.Item2; // B <- R
        color.Item2 = temp;        // R <- B
        indexer[y, x] = color;
    }
}
```

### TypeSpecificMat (faster)
```c#
Mat mat = new Mat("lenna.png", LoadMode.Color);

var indexer = mat.GetGenericIndexer<Vec3b>();
for (int y = 0; y < mat.Height; y++)
{
    MatOfByte3 mat3 = new MatOfByte3(mat);
    var indexer = mat3.GetIndexer();
    for (int y = 0; y < mat.Height; y++)
    {
        for (int x = 0; x < mat.Width; x++)
        {
            Vec3b color = indexer[y, x];
            byte temp = color.Item0;
            color.Item0 = color.Item2; // B <- R
            color.Item2 = temp;        // R <- B
            indexer[y, x] = color;
        }
    }
}
```