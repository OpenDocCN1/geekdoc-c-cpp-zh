| VB | C# |
| :--- | :--- |
| `Label1.Text = "Befriedigend"`<br>`Else`<br>`Label1.Text = "Nicht erlaubte Zensur!"`<br>`End If` | `label1.Text = "Befriedigend";`<br>`else`<br>`label1.Text = "Nicht erlaubte Zensur!";` |
| `Select Case zensur`<br>`Case 1: label1.Text = "Sehr gut"`<br>`Case 2: label1.Text = "Gut"`<br>`Case 3: label1.Text = "Mmm"`<br>`Case Else`<br>`Label1.Text = "????"`<br>`End Select` | `switch (zensur)`<br>`{`<br>`case 1: label1.Text = "Sehr gut"; break;`<br>`case 2: label1.Text = "Gut"; break;`<br>`case 3: label1.Text = "Mmm"; break;`<br>`default:`<br>`label1.Text = "???"; break;`<br>`}` |
| `Try`<br>`c = a / b`<br>`Me.Text = c.ToString`<br>`Catch ex As Exception`<br>`MessageBox.Show(ex.Message)`<br>`End Try` | `try`<br>`{`<br>`c = a / b;`<br>`this.Text = c.ToString();`<br>`}`<br>`catch(Exception ex)`<br>`{`<br>`MessageBox.Show(ex.Message);`<br>`}` |

# Schleifen

| VB | C# |
| :--- | :--- |
| `For i As Integer = 1 To 10`<br>`ListBox1.Items.Add("Hallo!")`<br>`Next i` | `for (int i = 1; i <= 10; i++)`<br>`listBox1.Items.Add("Hallo!");` |
| `Do While i <= 10`<br>`ListBox1.Items.Add("Hallo!")`<br>`i += 1`<br>`Loop` | `while (i <= 10)`<br>`{`<br>`listBox1.Items.Add("Hallo!");`<br>`i++;`<br>`}` |
| `Do`<br>`ListBox1.Items.Add("Hallo!")`<br>`i += 1`<br>`Loop While i <=10` | `do`<br>`{`<br>`listBox1.Items.Add("Hallo!");`<br>`i++;`<br>`} while (i <= 10);` |