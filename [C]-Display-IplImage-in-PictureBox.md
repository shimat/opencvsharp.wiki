```c#
Bitmap bitmap = null;
using (IplImage ipl = new IplImage("bar.png", LoadMode.Color)) {
    bitmap = ipl.ToBitmap();
}

Form form = new Form {
    Text = "Display IplImage in PictureBox",
    ClientSize = bitmap.Size,
};

PictureBox pictureBox = new PictureBox {
    Dock = DockStyle.Fill,
    SizeMode = PictureBoxSizeMode.StretchImage,
    Image = bitmap,
};
form.Controls.Add(pictureBox);
form.ShowDialog();
```

For this purpose, you can also use **OpenCvSharp.UserInterface.PictureBoxIpl**.
```c#
var pictureBox = new OpenCvSharp.UserInterface.PictureBoxIpl();
pictureBox.ImageIpl = new IplImage("bar.png", LoadMode.Color);
```