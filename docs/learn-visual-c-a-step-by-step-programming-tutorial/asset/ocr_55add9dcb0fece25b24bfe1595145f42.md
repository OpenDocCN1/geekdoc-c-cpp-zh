```
ballY = 0;
ballDir = 1;
myDisplay = pnlDisplay.CreateGraphics();
myBall = Image.FromFile(Application.StartupPath + "\\ball.gif"); pnlDisplay_Paint(null, null);
}
```

+   5. Use this code in the frmBall FormClosing event to dispose of objects: private void
+   frmBall_FormClosing(object sender, FormClosingEventArgs e) {
+       // dispose of objects
+       myDisplay.Dispose();
+       myBall.Dispose();
+   }

+   6. Write a btnStart Click event method to toggle the timer: private void btnStart_Click(object sender,
+   EventArgs e)
+   {
+       // toggle timer
+       if (timBall.Enabled)
+       {
+           timBall.Enabled = false;
+           btnStart.Text = "&Start";
+       }
+       else
+       {
+           timBall.Enabled = true;
+           btnStart.Text = "&Stop";
+       }
+   }

+   7. The timBall Tick event controls the bouncing ball position: private void timBall_Tick(object sender,
+   EventArgs e)
+   {
+       // determine ball position and draw it
+       ballY += (int) (ballDir * pnlDisplay.ClientSize.Height / 50); // check for bounce
+       if (ballY < 0)
+       {
+           ballY = 0;
+           ballDir = 1;
+       }