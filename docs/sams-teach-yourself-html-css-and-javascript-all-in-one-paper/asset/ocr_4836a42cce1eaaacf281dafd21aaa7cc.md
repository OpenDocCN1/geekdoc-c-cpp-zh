# LISTING 15.8 Continued

```
<script type="text/javascript">
function AddText() {
if (!document.getElementById) return;
var sentence=document.form1.sentence.value;
var node=document.createTextNode(" + sentence);
document.getElementById("p1").appendChild(node);
document.form1.sentence.value="";
}
</script>
</head>
<body>
<h1 id="head1">Create Your Own Content</h1>
<p id="p1">Using the W3C DOM, you can dynamically add sentences to this paragraph. Type a sentence and click the Add Button.</p>
<form action="" name="form1">
<div>
<input type="text" name="sentence" size="65" />
<input type="button" value="Add!" onclick="AddText();" />
</form>
</div>
</body>
</html>
```

In this example, the <p> section defines the paragraph that will hold the added text. The <form> section defines a form with a text field called sentence, and an Add button, which calls the AddText() function. This function is defined in the header.

The AddText() function first assigns the sentence variable to the text typed in the text field. Next, it creates a new text node containing the sentence and appends the new text node to the paragraph.

Load this document into a browser to test it and try adding several sentences by typing them and clicking the Add button. Figure 15.9 shows this document after several sentences have been added to the paragraph.