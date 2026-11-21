+   It initializes a new formidable object with the upload directory and a setting to keep the file extension.

+   The .parse() method is called with the Express Request object (req) and a callback function that runs once the upload has completed. The callback is passed an error message (err), the (non-file) data fields, and a files object.

+   If a single, non-empty image property exists in files, the data object is supplemented with information about the image. Formidable places it in the uploads directory with a unique GUID filename to ensure it can't clash with previous uploads.

+   The data.imageurl property is defined by extracting the filename from the file path and prepending a slash / to define a URL that resolves to the static directory.

```
// render form
// use .all to handle initial GET and POST
app.all('/', (req, res, next) => {
if (req.method === 'GET' || req.method === 'POST') {
// parse uploaded file data
const form = formidable({
uploadDir: cfg.dir.uploads,
keepExtensions: true
});
form.parse(req, (err, data, files) => {
if (err) {
next(err);
return;
}
if (files && files.image && files.image.size > 0) {
data.filename = files.image.originalFilename;
data.filetype = files.image.mimetype;
data.filesize = Math.ceil(files.image.size / 1024) + ' KB';
data.uploaddto = files.image.filepath;
data.imageurl = '/' + parse(files.image.filepath).base;
}
res.render('form', { title: 'Parse HTTP POST file data',
data });
```