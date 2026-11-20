+   read Perf data (created by Perf record) and display annotated code

+   command line interface has following form:

```
perf annotate [options]
```

+   some common options include:

| Option | Description |
| :--- | :--- |
| `-i file` | set input file to `file` |
| `-s sym` | annotate symbol `sym` |
| `-d dsos` | only consider symbols in DSO/object files `dsos` |
| `-v` | increase verbosity level |
| `-l` | print matching source lines |
| `-P` | do not shorten displayed pathnames |
| `-k file` | set vmlinux pathname to `file` |
| `--stdio` | use stdio interface |
| `--no-source` | disable displaying of source code |

+   input file defaults to `perf.data`