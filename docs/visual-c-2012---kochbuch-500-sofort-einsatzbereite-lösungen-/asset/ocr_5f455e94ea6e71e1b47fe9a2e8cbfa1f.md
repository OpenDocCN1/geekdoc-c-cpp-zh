```
public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
    }
}
```

Diese Werte können Sie auch direkt im Eigenschaftenfenster zuweisen:

```
trackBar1.Maximum = 10000;
trackBar1.LargeChange = 1;
trackBar2.Maximum = 10000;
trackBar2.Value = 1000;
trackBar2.LargeChange = 100;
timer1.Interval = 100;
}
```

Eine Instanz unseres Multimedia-Players erzeugen:

```
private C_MCI myMCI = new C_MCI();
```

Korrekturfaktor für TrackBar-Anzeige:

```
private float kF = 1;
```

Eine Multimedia-Datei öffnen:

```
private void button1_OpenFile_Click(object sender, EventArgs e)
{
    if (openFileDialog1.ShowDialog() == DialogResult.OK)
    {
        myMCI.Open(openFileDialog1.FileName);
    }
}
```

Bei der Berechnung des Korrekturfaktors ist eine Typkonvertierung erforderlich, da sonst die Nachkommastellen abgeschnitten werden:

```
kf = Convert.ToSingle(myMCI.Length) / trackBar1.Maximum;
toolStripStatusLabel1.Text = openFileDialog1.FileName;
button2.Text = "PLAY";
}
```

Die Schaltfläche PLAY/STOPP:

```
private void button2_Click(object sender, EventArgs e)
{
    if (button2.Text == "PLAY")
    {
        myMCI.Play();
        timer1.Enabled = true;
        button2.Text = "STOPP";
    }
    else
    {
        myMCI.Stop();
    }
}
```