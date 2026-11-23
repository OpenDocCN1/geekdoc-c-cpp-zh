```
{
// Set drawing flag.
m_bDrawFanBlade = true;

// Force redraw.
// Invalidate();
Update();

// Reset drawing flag.
m_bDrawFanBlade = false;
}

private void
mItemAnimate_Click(object sender, EventArgs e)
{
// Store current value.
int degTextRotateTemp = m_degTextRotate;

// Use degrees as rotational increment.
int cIncrement;
cIncrement = (m_degTextRotate == 0) ?
20 : m_degTextRotate;

for (int i = 0; i < 360; i += cIncrement)
{
m_degTextRotate = i;
Invalidate();
Update();
}

// Reset current value.
m_degTextRotate = degTextRotateTemp;
Invalidate();
Update();
}
} // Class
```

# 12.3 Placing Text

In a graphical world, text is treated as a graphical object. This has some nice benefits. You can freely mix text and graphical images together. You can also use several fonts together to create a richer style of output. The drawback to this added power is that some effort is required to coordinate the placement of the various graphical objects in the available drawing area. By contrast, a console-style application can send its text to an output