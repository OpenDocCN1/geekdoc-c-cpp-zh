# 3.13.1 DISPLAYING AN IMAGE WITH THE SDL LIBRARY

The Simple DirectMedia Layer (SDL) library is a low-level, cross-platform library that provides hardware access in multimedia applications. One of the many uses of SDL is to display images.

Here's a step-by-step guide on how to display an image using SDL in C:

# Step 1: Include SDL and SDL Image Headers

The first step is to include the necessary header files. You'll need the main SDL header, as well as the SDL_image header.

C:

```
#include <SDL2/SDL.h>
#include <SDL2/SDL_image.h>
```

# Step 2: Initialize SDL

Before using any SDL functionality, you need to initialize the library.

C:

```
if (SDL_Init(SDL_INIT_VIDEO) < 0) {
    printf("SDL could not initialize! SDL Error: %s\n", SDL_GetError());
    return 1;
}
```