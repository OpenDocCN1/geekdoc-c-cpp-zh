See Figure 12-46 for approximate placement of all these Controls.

![](bbox=[0.14, 0.13, 0.53, 0.43])

# Figure 12-46 Developing the BreakfastOptionForm

3. Double-click the title bar of the BreakfastOptionForm to generate a method named BreakfastOptionForm_Load(). Within this method, you can type statements that execute each time the Form is created. Add the following statements within the BreakfastOptionForm class, which declare three constants representing prices for different breakfast options. Within the BreakfastOptionForm_Load() method, set the priceLabel Text to the lowest price by default when the Form loads.

```
public partial class BreakfastOptionForm : Form
{
    private const double CONT_BREAKFAST_PRICE = 6.00;
    private const double FULL_BREAKFAST_PRICE = 9.95;
    private const double DELUXE_BREAKFAST_PRICE = 16.50;
    public BreakfastOptionForm()
    {
        InitializeComponent();
    }
    private void BreakfastOptionForm_Load
        (object sender, EventArgs e)
    {
        priceLabel.Text = "Price: " +
            CONT_BREAKFAST_PRICE.ToString("C");
    }
}
```