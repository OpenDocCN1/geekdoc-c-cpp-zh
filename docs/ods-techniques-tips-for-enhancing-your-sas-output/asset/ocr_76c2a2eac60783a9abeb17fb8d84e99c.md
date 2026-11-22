![](bbox=[0.06, 0.03, 0.95, 0.3])

# Recording Actions in the Documents Window

In the last tip, you learned how you can modify the table of contents using the documents window. This is really handy, but it has one major downfall. If you generate the document again, all of your modifications will be lost and you will have to replicate all of your changes manually. Luckily, there is a way to record your actions so that you can reapply them. If you select the Documents window and look under the **View** menu, you will see a selection called **Document Recorder**. When you select this, a new window will pop up. This is a code window that contains the PROC DOCUMENT code you can run to replicate the actions you are doing through the user interface.

If you turn the Document Recorder on and do the same modifications from the previous tip, you will get the following code.

```
PROC DOCUMENT;

DOC NAME=Work.Mydoc;

COPY \Attributes#1 TO \Attributes#1;

COPY \EngineHost#1 TO \EngineHost#1;

COPY \Variables#1 TO \Variables#1;

COPY \Print#1\Print#1 TO \Print#2;

DELETE \Print#1;

DELETE \Contents#1;
```