```
int opl = System.Int32.Parse(textBox1.Text);
int op2 = System.Int32.Parse(textBox2.Text);
int res = berechne(op1, op2);
textBox4.Text = res.ToString();
}
catch (System.Exception ex)
{
textBox4.Text = ex.Message;
}
...
```

**HINWEIS:** Achten Sie darauf, dass im obigen Code an zwei unterschiedlichen Stellen eine Fehlerbehandlung erfolgt (Fettdruck)!

# Test

Ihrer Experimentierfreude sind nun keine Grenzen gesetzt, dank der doppelten Fehlerbehandlung werden Sie großzügig mit Informationen versorgt und es wird Ihnen nicht gelingen, das Programm zum Absturz zu bewegen.

![](bbox=[0.126, 0.495, 0.615, 0.525])

![](bbox=[0.275, 0.535, 0.775, 0.565])

Auch bei der gefürchteten Division durch null erfolgt anstelle des Ergebnisses eine vernünftige Fehlermeldung:

![](bbox=[0.126, 0.645, 0.615, 0.675])

# Bemerkung

Sie können leicht nachprüfen, dass das Ergebnis der Modulo-Division gleich dem Restwert ist, wie er bei Integer-Division übrig bleibt, z.B.:

![](bbox=[0.126, 0.775, 0.875, 0.795])

Der Rest ist 1:

![](bbox=[0.126, 0.835, 0.875, 0.855])