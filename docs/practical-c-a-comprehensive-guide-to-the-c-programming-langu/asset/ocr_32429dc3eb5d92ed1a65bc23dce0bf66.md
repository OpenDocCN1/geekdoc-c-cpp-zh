```
```cpp
"__kernel void nbody(__global float4* pos, __global float4* vel, const float dt, const float softeningSquared, const int numBodies) ("
"  int i = get_global_id(0);" // Get the global ID
"  float4 myPos = pos[i];" // Get the position of the current body
"  float4 acc = (float4)(0.0f, 0.0f, 0.0f, 0.0f);" // Initialize the acceleration
"  for (int j = 0; j < numBodies; j++) {" // Loop over all bodies
"    float4 pos2 = pos[j];" // Get the position of the other body
"    float4 r = pos2 - myPos;"; // Calculate the displacement vector
"    float distSqr = r.x * r.x + r.y * r.y + r.z * r.z + softeningSquared;"; // Calculate the distance squared
"    float invDist = 1.0f / sqrt(distSqr);" // Calculate the inverse distance
"    float invDistCube = invDist * invDist * invDist;"; // Calculate the inverse distance cubed
"    float s = pos2.w * invDistCube;"; // Calculate the scale factor
"    acc += s * r;"; // Accumulate the acceleration
"  }"
"  float4 oldVel = vel[i];" // Get the velocity of the current body
"  oldVel += acc * dt;"; // Update the velocity
"  myPos += oldVel * dt;"; // Update the position
"  pos[i] = myPos;"; // Write the position back to the global array
"  vel[i] = oldVel;"; // Write the velocity back to the global array
"}"
"int main() {"
"  // Define the number of bodies and the time step"
"  int numBodies = 1000;"
"  float dt = 0.01f;"
"  float softeningSquared = 0.00125f;"
"  // Allocate memory for the position and velocity arrays"
"  float4 *pos = (float4 *)malloc(sizeof(float4) * numBodies);"
"  float4 *vel = (float4 *)malloc(sizeof(float4) * numBodies);"
"  // Initialize the position and velocity arrays"
"  for (int i = 0; i < numBodies; i++) {"
"    pos[i] = (float4){(float)rand()/RAND_MAX, (float)rand()/RAND_MAX, (float)rand()/RAND_MAX, 1.0f};
```
```