Last but not least soll unser Button nicht nur zur Dekoration da sein, sondern auch auf das Click-Ereignis reagieren:
this.button1.Click += new System.EventHandler(this.button1_Click);

Obige Zeile geht auch kürzer zu schreiben, ist dann allerdings nicht mehr ganz so aussagekräftig:
button1.Click += button1_Click; // verkürzte Notation

Den Rahmencode für den Eventhandler müssen Sie diesmal komplett per Hand eintippen, da Ihnen Visual Studio dabei nicht helfen kann:
private void button1_Click(object sender, System.EventArgs e)
{
    this.Close();
}

# Test

Sofort nach dem Start ist wie von Geisterhand der neue Button da und erfüllt seine Aufgabe:

![](bbox=[0.123, 0.475, 0.535, 0.655])

# Bemerkungen

+   - Nach dem gleichen Prinzip können Sie jedes beliebige Steuerelement zur Laufzeit erzeugen.
+   - Weitere Details zur Ereignisbehandlung finden Sie z.B. im Rezept
+     - R77 Tastatureingaben für mehrere TextBoxen filtern