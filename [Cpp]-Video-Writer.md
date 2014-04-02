```c#
// Opens a camera device
VideoCapture capture = new VideoCapture(0);

// Read movie frames and write them to VideoWriter 
Size dsize = new Size(640, 480);
using (VideoWriter writer = new VideoWriter(OutVideoFile, -1, capture.Fps, dsize))
{
    Console.WriteLine("Converting each movie frames...");
    Mat frame = new Mat();
    while(true)
    {
        // Read image
        capture.Read(frame);
        if(frame.Empty())
            break;

        Console.CursorLeft = 0;
        Console.Write("{0} / {1}", capture.PosFrames, capture.FrameCount);

        // grayscale -> canny -> resize
        Mat gray = new Mat();
        Mat canny = new Mat();
        Mat dst = new Mat();
        Cv2.CvtColor(frame, gray, ColorConversion.BgrToGray);
        Cv2.Canny(gray, canny, 100, 180);
        Cv2.Resize(canny, dst, dsize, 0, 0, Interpolation.Linear);
        // Write mat to VideoWriter
        writer.Write(dst);
    } 
}
```