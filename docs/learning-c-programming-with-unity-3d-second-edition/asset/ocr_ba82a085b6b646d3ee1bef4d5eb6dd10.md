```
// get some data for floor size
FloorGenerator generator = GetComponent<FloorGenerator>();
// get safe area
int maxW = 1 + generator.Width - MaxRoomWidth;
int maxD = 1 + generator.Depth - MaxRoomDepth;
```

Collect the data required to calculate the safe area. The generator object is the FloorGenerator used in the last chapter to create the floor tiles. This provides us with our maximum size minus the maximum size for a room.

```
for (int i = 0; i < RoomCount; i++)
{
    // a point somewhere in the safe zone
    int x = Random.Range(1, maxW);
    int z = Random.Range(1, maxD);
    MakeRoom(x, z, generator);
}
```

Using the maximum sizes we can populate the scene with the number of rooms requested. The function MakeRoom takes a random position in the safe area and creates a random position in the safe area.

```
void MakeRoom(int x, int z, FloorGenerator generator)
{
    // make a room size startPoint + width/height
    int sizeX = x + Random.Range(5, MaxRoomWidth);
    int sizeZ = z + Random.Range(5, MaxRoomDepth);
```

The MakeRoom function takes the starting point and generates a randomly sized room with a minimum of 5 to the maximum specified in the editor. The size value is then used in an imbedded for loop. The logic starts with the following:

```
// generate walls for the room
for (int sX = x; sX < sizeX; sX++)
{
    for (int sZ = z; sZ < sizeZ; sZ++)
    {
```

A for loop to iterate across and for each step across we step down the Z axis. A check for either the north south edge or the east west edge is made to generate a wall.

```
bool isEdge = sX == x || sX == sizeX - 1 || sZ == z || sZ == sizeZ - 1;
if (isEdge)
{
    GameObject wall = Instantiate(Wallobject, transform);
    WallObjectList.Add(wall);
    wall.transform.position = new Vector3()
    {
        x = sX - (generator.Width / 2),
        z = sZ - (generator.Depth / 2)
    };
}
```