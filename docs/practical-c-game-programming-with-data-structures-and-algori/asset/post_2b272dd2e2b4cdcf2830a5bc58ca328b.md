
- Working with vertex and fragment programs • 177
- Vertex program (vertex shader) • 178
- Fragment program (fragment/pixel shader) • 183
- Passing data from CPU to GPU • 184

### Lighting up the world .................................... 186

- Understanding directional light • 187
- Understanding point lights • 190
- Rendering with multiple lights • 191

### Achieving better realism .................................... 195

- Describing the surface properties • 195
- Rendering with normal mapping • 196
- Summary .................................... 204

## Chapter 7: Rendering a 3D Game World .................................... 205

- Technical requirements .................................... 206
- Rendering imposters (billboards) .................................... 206
- Making 2D look like 3D • 207
- Rendering visual effects with particle systems .................................... 211
- Implementing particle animation effects • 212
- Multi-pass rendering effects .................................... 216
- Rendering shadows • 216
- Shadow map creation (first pass) • 217
- Shadow application (second pass) • 217
- Softening the shadow edges • 227
- Creating a large outdoor landscape .................................... 229
- Height-mapping 3D terrain • 230
- Rendering terrain with level of detail (LOD) • 235
- Implementing level of detail with quadtree • 236
- Building a quadtree for the terrain • 240
- Traversing the quadtree for terrain rendering • 242
- Rendering a skybox • 247

## Part 3: Breathing Life into Your Games 251

## Chapter 8: Animating Your Characters 253

- Technical requirements ........................ 254
- Understanding keyframe animation ............ 254
- Understanding motion techniques • 256
- Linear interpolation • 256
- Ease-in/ease-out interpolation • 257
- Ease-in-out • 259
- Learning about skeletal animation ............ 260
- Understanding 3D motion related to mathematics • 260
- Vector • 260
- Quaternion • 261
- Matrix • 262
- Skeletal animation keyframes • 262
- Demo8a – playing animation with interpolation • 263
- Frame-by-frame animation implementation • 264
- Interpolation playback implementation • 264
- Transitioning between animations • 266
- Demo8b – transitioning animations with two channels • 268
- Using inverse kinematics .................... 273
- Understanding the robotic arm scenario • 274
- Learning the fundamental terms and mathematical concepts • 274
- Understanding the algorithm • 276
- Demo8c – using IK to simulate a robotic arm • 276
- Summary .................................... 281

## Chapter 9: Building AI Opponents 283

- Technical requirements .................................................................... 284
- Understanding Finite State Machines .................................................... 284
- Example of an FSM • 284
- Implementing an FSM • 285
- Demo9a: Controlling character animation with an FSM ............................ 289
- Using a Behavior Tree to make decisions .............................................. 292
- Example of a BT • 293
- Implementation of a BT • 294
- Steering for movement ...................................................................... 299
- Demo9b: Using an FSM and BT to control the NPC ................................... 301
- Understanding A* pathfinding ............................................................. 305
- How A* works • 305
- Processing data with a priority queue • 305
- Calculating path node priority values • 307
- The versatility of A* • 307
- Delving into an A* on a grid example • 308
- Demo9c: Pathfinding in action with character movement .......................... 309
- Summary ...................................................................................... 314

## Chapter 10: Machine Learning Algorithms for Game AI 315

- Technical requirements ...................................................................... 316
- Reviewing the evolution of AI ............................................................. 316
- Learning the basic concepts of a neural network .................................... 317
- Understanding how neural networks predict ............................................ 321
- Understanding how neural networks learn .............................................. 326
- Step 1: Predicting outputs • 326
- Step 2: Calculating the output errors • 326
- Step 3: Propagating errors backward • 326
- Step 4: Updating the weights • 328

### Demo10: An AI-controlled turret defense game ........................ 331

- Getting started with training and playing Demo10 • 332
- Controlling the turret with the TurretController class • 333
- Understanding learning rate, epochs, and training cost • 336
- Understanding training cost and gradient descent • 337
- Training the models • 338

### Summary ............................................................ 344

## Part 4: Reflecting and Moving Forward ........................ 347

## Chapter 11: Continuing Your Learning Journey ................ 349

- Recapping your journey ........................................ 349
- Extending Knight for your game project ...................... 352
- Extending the rendering feature through a component • 352
- Separating gameplay logic and rendering • 353
- Decoupling gameplay logic and rendering – the approaches • 355
- Looking forward ................................................... 357
- Expanding your knowledge: Becoming an expert • 357
- Future learning suggestions • 359
- Summary ............................................................ 360
- Cheers to your success! • 361

## Other Books You May Enjoy .................................... 365

## Index .............................................................. 369

## Preface

Game development is a unique and fascinating field where creativity meets technical expertise. At its core, every game is built upon a foundation of efficient data structures and algorithms, enabling seamless gameplay, intelligent AI, and immersive worlds. Whether you’re designing smooth character movement, optimizing rendering performance, or implementing complex game AI, a strong understanding of these foundational concepts is essential.

This book, Practical C++ Game Programming with Data Structures and Algorithms, is designed to bridge the gap between theoretical knowledge and practical game programming. While many books cover data structures and algorithms from a general perspective, this book focuses specifically on their applications in game development, providing real-world examples and C++ implementations tailored for interactive experiences.

This book is structured around practical applications rather than strict learning methodologies, making it both an effective guide for learning and a valuable reference for game developers. To reinforce key concepts, it provides sample projects that demonstrate the natural, real-world usage of the introduced algorithms. These projects are built using raylib, a free and lightweight graphics library, with a simple engine layer, Knight, designed on top of it to facilitate hands-on learning.

Practical C++ Game Programming with Data Structures and Algorithms focuses on C++ programming, utilizing basic C and C++ syntax while intentionally avoiding complex data types and advanced modern C++ features. This approach ensures that readers can concentrate on understanding game algorithms without being overwhelmed by intricate language details, making the content accessible to both beginners and experienced developers.

Reading this book offers several key benefits that will support your learning journey. First, it is designed to streamline the learning process, making it easier to grasp complex concepts efficiently. The structured organization of topics eliminates the need for scattered searches, allowing you to focus on relevant information without wasting time on unrelated materials. Additionally, this book serves as a reliable reference guide, providing a comprehensive resource that you can revisit for deeper study and practical application.

As you start this journey, I encourage you to stay curious, take your time, and enjoy the process of learning by doing. Game development can feel complex at times, but every step you take builds your skills and brings you closer to creating something truly your own.
