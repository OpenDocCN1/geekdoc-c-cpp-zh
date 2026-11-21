```
gulp.task("copyAssets", function () {
var assets = {
"assets": "*.js"
}
for (var file in assets) {
gulp.src(paths.assets + assets[file])
.pipe(gulp.dest(paths.root + file));
}
});
```