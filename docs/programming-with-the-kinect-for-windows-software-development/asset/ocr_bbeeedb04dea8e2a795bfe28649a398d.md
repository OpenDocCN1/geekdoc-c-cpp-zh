So, the main job of the following code (which you need to add in the Game1 class) is to detect and store the position and orientations of the saber-holding hand of each player:

```
using System.Linq;
Skeleton[] skeletons;

Vector3 p1LeftHandPosition { get; set; }
Matrix p1LeftHandMatrix { get; set; }
bool p1IsActive { get; set; }

Vector3 p2LeftHandPosition { get; set; }
Matrix p2LeftHandMatrix { get; set; }
bool p2IsActive { get; set; }

void GetSkeletonFrame()
{
    if (kinectSensor == null)
        return;

    SkeletonFrame frame = kinectSensor.SkeletonStream.OpenNextFrame(0);

    if (frame == null)
        return;

    if (skeletons == null)
    {
        skeletons = new Skeleton[frame.SkeletonArrayLength];
    }
    frame.CopySkeletonDataTo(skeletons);

    bool player1 = true;

    foreach (Skeleton data in skeletons)
    {
        if (data.TrackingState == SkeletonTrackingState.Tracked)
        {
            foreach (Joint joint in data.Joints)
            {
                // Quality check
                if (joint.TrackingState != JointTrackingState.Tracked)
                    continue;

                switch (joint.JointType)
                {
                    case JointType.HandLeft:
                    {
                        if (player1)
                        {
                            p1LeftHandPosition = joint.Position.ToVector3();
                            p1LeftHandMatrix = data.BoneOrientations.Where(
                            b => b.EndJoint == JointType.HandLeft)
                            .Select(b => b.AbsoluteRotation).FirstOrDefault().Matrix.ToMatrix();
                        }
                        else
                        {
                            p2LeftHandPosition = joint.Position.ToVector3();
                            p2LeftHandMatrix = data.BoneOrientations.Where(
                        }
                    }
                }
            }
        }
    }
}
```