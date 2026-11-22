We also need to initialize the SDL_image library. This library extends SDL's image loading capabilities, and is necessary for loading image formats like JPEG and PNG.

C:

```
int imgFlags = IMG_INIT_PNG;
if ((IMG_Init(imgFlags) & imgFlags)) {
    printf("SDL_image could not initialize! SDL_image Error: %s\n", IMG_GetError());
    return 1;
}
```

# Step 3: Create a Window

Next, we create an SDL window where we can draw our image.

C:

```
SDL_Window* window = SDL_CreateWindow("SDL Image Display",
SDL_WINDOWPOS_UNDEFINED, SDL_WINDOWPOS_UNDEFINED, 800, 600,
SDL_WINDOW_SHOWN);
if (!window) {
    printf("Window could not be created! SDL Error: %s\n", SDL_GetError());
    return 1;
}
```

# Step 4: Load an Image

Now we can load our image. We'll use the `IMG_Load` function from the SDL_image library.

C:

```
SDL_Surface* image = IMG_Load("path_to_your_image.png");
if (!image) {
    printf("Unable to load image! SDL_image Error: %s\n", IMG_GetError());
```