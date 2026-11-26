# Drawing with Z-Index Ordering

What You'll Learn in This Hour:

+   - Prioritized drawing
+   - Sprite class changes
+   - SpriteBatch changes
+   - Z-Index Demo

This will be the final hour of discussing sprite programming, because we have tackled the subject thoroughly throughout Part II, “Sprite Programming,” with many detailed examples. It goes without saying that one cannot build a commercial-quality game as a book example, but we will at least have the tools available to build such a game with a focus on 2D gameplay. There is much to be said about a fully rendered 3D game, even on the small platform of the WP7, but rather than making a half-baked attempt at both, this book is going fully into the depths of 2D sprite-based programming, which is where most programmers new to the platform will want to start anyway. Beyond these concepts and techniques, any XNA book that covers 3D rendering will also work on WP7 (although custom shaders are not supported on this hand-held device).

# Prioritized Drawing

We already have the ability to perform prioritized “z-index” drawing of a sprite image with the SpriteBatch.Draw() method, and we have been using the z-index parameter all along, just set to a value of zero. This effectively gave every sprite the same priority. When that is the case, priority will be based entirely on the order at which sprites are drawn (in gameplay code). SpriteBatch.Draw() has the capability to automatically prioritize the drawing of some sprites over the top of other sprites using this z-index buffer.