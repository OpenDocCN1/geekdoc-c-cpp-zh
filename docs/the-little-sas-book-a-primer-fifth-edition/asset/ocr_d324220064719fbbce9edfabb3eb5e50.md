# 5.1 Concepts of the Output Delivery System

You might think that procedures produce output. They don't. Technically, procedures produce only data. Then they send that data to the Output Delivery System (ODS) which determines where the output should go and what it should look like when it gets there. That means the question to ask yourself is not whether you want to use ODS—you always use ODS. The question is whether to accept default output or choose something else.

![](bbox=[0.15, 0.2, 0.4, 0.35])

ODS is like a busy airport. Passengers arrive by car and bus. Once at the airport, passengers check baggage, pass security, eventually board a plane, and fly out to their destinations. In ODS, data are like passengers arriving from various procedures. ODS processes each set of data and sends it off to its proper destination. In fact, different types of ODS output are called destinations. What your data look like when they get to their destination is determined by templates. A template is a set of instructions telling ODS how to format your data. These two concepts—destinations and templates—are fundamental to understanding what you can do with ODS.

# **Destinations**

Starting with SAS 9.3 if you don't specify a destination, your output will be sent, by default, to HTML when you use the SAS windowing environment in Microsoft Windows or UNIX. With SAS 9.2 and earlier, the default destination was LISTING. LISTING is still the default for programs run in batch or in other operating environments. Here are the major destinations:

+   - HTML: Hypertext Markup Language
+   - LISTING: text output
+   - PDF: Portable Document Format
+   - PS: PostScript
+   - PRINTER: high-resolution printer output
+   - RTF: Rich Text Format
+   - MARKUP: markup languages including XML
+   - DOCUMENT: output document
+   - OUTPUT: SAS data set

Most of these destinations are designed to create output for viewing on a screen or for printing. The LISTING destination is what appears in the Output window in the SAS windowing environment, or in the listing or output file if you use batch mode. The MARKUP destination is a general purpose tool for creating output in formats defined by tags. This includes XML (eXtensible Markup Language), EXCELX, LaTeX, CSV (comma-separated values), and many other formats where data can be thought of as separated by tags. The OUTPUT destination creates SAS data sets. The DOCUMENT destination, on the other hand, allows you to create a reusable output “document” that you can re-render for any destination. So, if your boss decides he really wants that report in PDF, not RTF, you can replay the output document without having to rerun the entire SAS program that created the data. With an output document, you can also rearrange, duplicate, or delete tables to further customize your output.