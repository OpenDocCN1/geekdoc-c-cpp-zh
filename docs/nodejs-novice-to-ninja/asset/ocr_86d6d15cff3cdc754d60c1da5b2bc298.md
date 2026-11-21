# # Processing Uploaded Files

Receiving file uploads in Express is gloriously simple compared to some languages. However, it requires a third-party module such as formidable to parse incoming streamed data to one or more files.

The example code in `code/ch06/express-file` has a package.json file where Express, EJS, and Formidable are declared as project dependencies:

```
```json
"dependencies": {
  "js": "^3.1.6",
  "express": "^4.17.1",
  "formidable": "^2.0.1"
}
```
```

The template views/form.ejs defines a `<form>` with its method set to "post" and enctype set to "multipart/form-data". A field that allows images to be uploaded is also added:

```
```html
<input type="file" id="image" name="image" accept="image/*" />
```
```

The received data `<table>` also checks for an imageurl property in the data object and displays it using an `<img>` tag when found:

```
```ejs
<table>
<% for (const name in data) { %>
<tr>
<th><%= name %></th>
<td>
<%= data[name] %>
<% if (name === 'imageurl') { %>
<img src="<%= data[name] %>" alt="uploaded image" />
<% } %>
</td>
</tr>
<% } %>
</table>
```
```

The index.js entry script defines an uploads subdirectory, where uploaded files are stored:

```
```javascript
// Express application
```
```