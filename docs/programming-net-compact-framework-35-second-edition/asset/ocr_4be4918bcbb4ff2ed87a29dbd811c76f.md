# LISTING 10.9: The Main Form in ReadSmartMeter

```
public partial class ReadSmartMeter : Form
{
    ProviderClient g_PC;
    UsageClient g_usage;
    Cost g_CurrentCost = null;

    private string p_ProviderCode;
    public string g_CurrentProvider
    {
        get { return p_ProviderCode; }
        set
        {
            p_ProviderCode = value;
            string strProvider = g_PC.GetProviderName(value);
            labelProvider.Text = "Provider = " + strProvider;
        }
    }

    public ReadSmartMeter()
    {
        InitializeComponent();

        // Create connections to WCF services.
        g_PC = new ProviderClient();
        g_usage = new UsageClient();

        // Fetch list of provider codes.
        string[] astrPCodes = g_PC.GetAllProviderCodes();

        // Populate provider menu with provider codes.
        foreach (string str in astrPCodes)
        {
            MenuItem mi = new MenuItem();
            mi.Text = str;
            mi.Click += new
            System.EventHandler(this.menuProvider_Click);
            menuProvider.MenuItems.Add(mi);
            if (g_CurrentProvider == null)
                g_CurrentProvider = str;
        }
    }

    private void Recalc()
    {
        string str = (string)comboDate.SelectedItem;
        DateTime dt = DateTime.Parse(str);
        g_CurrentCost = new Cost(dt, g_CurrentProvider, "Customer");
    }

```