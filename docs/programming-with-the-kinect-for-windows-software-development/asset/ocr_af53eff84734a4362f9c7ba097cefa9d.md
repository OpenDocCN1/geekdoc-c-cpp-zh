```
{
    skeletonReplay = new ReplaySystem<ReplaySkeletonFrame>();
}

while (reader.BaseStream.Position != reader.BaseStream.Length)
{
    KinectRecordOptions header = (KinectRecordOptions)reader.ReadInt32();
    switch (header)
    {
        case KinectRecordOptions.Color:
            colorReplay.AddFrame(reader);
            break;
        case KinectRecordOptions.Depth:
            depthReplay.AddFrame(reader);
            break;
        case KinectRecordOptions.Skeletons:
            skeletonReplay.AddFrame(reader);
            break;
    }
}

public void Start()
{
    if (Started)
        throw new Exception("KinectReplay already started");

    Started = true;

    if (colorReplay != null)
    {
        colorReplay.Start();
        colorReplay.FrameReady += frame => synchronizationContext.Send(state =>
        {
            if (ColorImageFrameReady != null)
                ColorImageFrameReady(this,
                new ReplayColorImageFrameReadyEventArgs { ColorImageFrame = frame });
        }, null);
    }

    if (depthReplay != null)
    {
        depthReplay.Start();
        depthReplay.FrameReady += frame => synchronizationContext.Send(state =>
        {
            if (DepthImageFrameReady != null)
                DepthImageFrameReady(this,
                new ReplayDepthImageFrameReadyEventArgs { DepthImageFrame = frame });
    }, null);
}

    if (skeletonReplay != null)
    {
        skeletonReplay.Start();
        skeletonReplay.FrameReady += frame => synchronizationContext.Send(state =>
        {
            if (SkeletonFrameReady != null)
```