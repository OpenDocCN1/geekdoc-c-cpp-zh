```
return;
}
// RightHandOverHead
if (CheckHandOverHead(headPosition, rightHandPosition))
{
    RaisePostureDetected("RightHandOverHead");
    return;
}

// LeftHello
if (CheckHello(headPosition, leftHandPosition))
{
    RaisePostureDetected("LeftHello");
    return;
}

// RightHello
if (CheckHello(headPosition, rightHandPosition))
{
    RaisePostureDetected("RightHello");
    return;
}

Reset();
}

bool CheckHandOverHead(Vector3? headPosition, Vector3? handPosition)
{
    if (!handPosition.HasValue || !headPosition.HasValue)
        return false;

    if (handPosition.Value.Y < headPosition.Value.Y)
        return false;

    if (Math.Abs(handPosition.Value.X - headPosition.Value.X) > MaxRange)
        return false;

    if (Math.Abs(handPosition.Value.Z - headPosition.Value.Z) > MaxRange)
        return false;

    return true;
}

bool CheckHello(Vector3? headPosition, Vector3? handPosition)
{
    if (!handPosition.HasValue || !headPosition.HasValue)
        return false;

    if (Math.Abs(handPosition.Value.X - headPosition.Value.X) < MaxRange)
        return false;

    if (Math.Abs(handPosition.Value.Y - headPosition.Value.Y) > MaxRange)
        return false;

    if (Math.Abs(handPosition.Value.Z - headPosition.Value.Z) > MaxRange)
```