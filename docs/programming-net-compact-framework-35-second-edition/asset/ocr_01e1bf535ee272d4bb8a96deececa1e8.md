![](bbox=[0.34, 0.09, 0.65, 0.37])

Figure 1.2: Dispatcher Demonstrating the Operation of the Dispose and Finalize Methods

button. Aside from the message boxes, this class should serve as a starting point for any resource wrapping class that you might wish to write.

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