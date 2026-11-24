![](bbox=[0.36, 0.06, 0.66, 0.36])

# FIGURE 1.2: Disposer Demonstrating the Operation of
the Dispose and Finalize Methods

button. Aside from the message boxes, this class should serve as a starting
point for any resource wrapping class that you might wish to write.

# LISTING 1.1: Event Handlers That Allocate and Free the ResourceWrapper Class

```
ResourceWrapper rw = null;

private void cmdCreate_Click(object sender, EventArgs e)
{
    rw = new ResourceWrapper();
}

private void cmdDispose_Click(object sender, EventArgs e)
{
    if(rw == null)
        MessageBox.Show("rw == null -> Exception! ");
    else
        rw.Dispose();
}

private void cmdSuppress_Click(object sender, EventArgs e)
{
    if(rw == null)
        MessageBox.Show("rw == null -> Exception! ");
    else
        GC.SuppressFinalize(rw);
}

private void cmdDereference_Click(object sender, EventArgs e)
```