```
{
    class Program
    {
        static void Main(string[] args)
        {
            var excel = new Excel.Application();
            excel.Visible = true;
            excel.Workbooks.Add();
            excel.Cells[1, 1].Value = "Process Name";
            excel.Cells[1, 2].Value = "Memory Usage";

            var processes = Process.GetProcesses()
                .OrderByDescending(p => p.WorkingSet64)
                .Take(10);

            int i = 2;
            foreach (var p in processes)
            {
                excel.Cells[i, 1].Value = p.ProcessName;
                excel.Cells[i, 2].Value = p.WorkingSet64;
                i++;
            }

            var range = excel.Cells[1, 1];
            var chart = excel.ActiveWorkbook.Charts.Add(After: excel.ActiveSheet);
            chart.ChartWizard(
                Source: range.CurrentRegion,
                Title: "Memory Usage in " + Environment.MachineName);
            chart.ChartType = Excel.XlChartType.xl3DColumn;
            chart.CopyPicture(Excel.XlPictureAppearance.xlScreen,
                Excel.XlCopyPictureFormat.xlBitmap,
                Excel.XlPictureAppearance.xlScreen);
            var word = new Word.Application();
            word.Visible = true;
            word.Documents.Add();
            word.Selection.Paste();
        }
    }
}
```

As you can see, it works exactly like the one in Listing 24-1. However, this one is free from the annoying syntax noise.

From Listing 24-2 you can immediately recognize that there are no Type.Missing instances at all! Writing values to the Excel cells works as you expect. Look at the Charts.Add and ChartWizard methods. You can see that arguments are passed with parameter names. In Listing 24-2, no explicitly typed variable declarations are used.

Now, let's look behind the scenes, and examine the improvements that make this simplification possible.