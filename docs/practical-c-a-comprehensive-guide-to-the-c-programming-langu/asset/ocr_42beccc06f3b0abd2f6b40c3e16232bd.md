# # 3.14.4 PLAYING AUDIO WITH SDL LIBRARY

In this chapter, we will explore how to play sound in the C programming language. We will demonstrate how to load an audio sound file and play it using a library called SDL (Simple DirectMedia Layer), this code will allow us to verify all the performed operations on audio files in an organoleptic approche.

# ## Step 1: Set up the SDL library

Before we can play sound in C, we need to set up the SDL library. SDL provides a simple and cross-platform solution for multimedia operations, including sound playback.

You can download the SDL library from the official website: https://github.com/libsdl-org/SDL/releases and follow the installation instructions specific to your operating system.

# ## Step 2: Include the necessary headers and initialize SDL, Load and play the audio sound file

C:

```
```c
#include <stdio.h>
#include <SDL2/SDL.h>

int main() {
if (SDL_Init(SDL_INIT_AUDIO) < 0) {
printf("SDL initialization failed: %s\n", SDL_GetError());
return 1;
}
```
```