```
{
    ...
    private void Form_Load(object sender, EventArgs e)
    {
        CKunde kunde = new CKunde();
        Type tp = kunde.GetType();
        ListBox1.Items.Clear();
        ListBox1.Items.Add("Typ = " + tp.Name.ToString());
        ListBox1.Items.Add("");
        if (tp.IsClass)
        {
            ListBox1.Items.Add("----- Eigenschaften -----");
            foreach (PropertyInfo p in tp.GetProperties())
                ListBox1.Items.Add(p.Name.ToString());
            ListBox1.Items.Add("");
            ListBox1.Items.Add("----- Methoden -----");
            foreach (MethodInfo m in tp.GetMethods())
                if (m.IsPublic & !m.IsSpecialName)
                    ListBox1.Items.Add(m.Name.ToString());
            ListBox1.Items.Add("");
            ListBox1.Items.Add("----- Felder -----");
            foreach (FieldInfo f in tp.GetFields())
                ListBox1.Items.Add(f.Name.ToString());
        }
    }
}
```

HINWEIS: Fügen Sie dem Quellcode noch die Klasse CKunde hinzu (siehe Buchbeispiele).

# Test

![](bbox=[0.12, 0.64, 0.54, 0.93])