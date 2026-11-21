```
console.log('chunks ${ compress.chunks }');
console.log('file size ${ compress.lengthNew } - saved ${ Math.round(( compress.lengthOrig - compress.lengthNew ) / compress.lengthOrig * 100 )}');
});
```

Run the project code with an example HTML file of any size:

```
node filestream.js ./test/example.html ./test/output.html
```

![](bbox=[0.12, 0.3, 0.88, 0.5])

View the demonstration video to see the code in action.

This is a small demonstration of Node.js streams. Stream handling is a complex topic, and you may not use them often. In some cases, a module such as Express uses streaming under the hood but abstracts the complexity from you.

You should also be aware of data chunking challenges. A chunk could be any size and split the incoming data in inconvenient ways. Consider minifying this code:

```
<script type="module">
// example script
console.log('loaded');
</script>
```

Two chunks could arrive in sequence:

```
<script type="module">
```