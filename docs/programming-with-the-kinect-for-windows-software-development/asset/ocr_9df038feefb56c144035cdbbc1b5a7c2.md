```
GraphicsDevice.Clear(Color.Black);
GraphicsDevice.BlendState = BlendState.Opaque;
spriteBatch.Begin();
spriteBatch.Draw(colorTexture, new Rectangle(0, 0, GraphicsDevice.Viewport.Width,
GraphicsDevice.Viewport.Height), Color.White);
spriteBatch.End();

DrawSabre(new Vector3(0, 0, 0.5f), Matrix.Identity);

// Base
spriteBatch.Draw(gameTime());
}
```

The main part of this code to note here is the DrawSabre method, which stretches the Cube object with a scale matrix. It also takes a position and a rotation as parameters. You will use these parameters later to synchronize the position and the orientation of the saber with the position and the orientation of your hand.

Figure 11-5 shows the image that results when you add the basic saber object.

![](bbox=[0.16, 0.39, 0.7, 0.74])

FIGURE 11-5 The first display of the lightsaber: a stretched cube positioned at the center of the screen.

# Controlling the saber

To control the position and the orientation of the lightsaber, you use the Kinect skeleton stream to look for the position of the hand that will hold the saber. To make this application even more fun, you can support up to two players by handling two tracked skeletons—that is, you can effectively create a lightsaber duel.