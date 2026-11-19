
- 1. When there is input ready, call this slot.
- 2. tail -f filename.
- 3. Returns immediately, and now there is a child process running, "attached" to this process. When this process exits, the child tail process will also terminate.
- 4. Attempts to terminate this process.

The child process can be treated as a sequential I/O device with two predefined output channels that represent two separate streams of data: `stdout` and `stderr`. The parent process can select an output channel with `setReadChannel()` (default is `stdout`). The signal `readyReadStandardOutput()` is emitted when data is available on the selected channel of the child process. The parent process can then read its output by calling `read()`, `readLine()`, or `getChar()`. If the child process has standard input enabled, the parent can use `write()` to send data to it.

Example 17.3 shows the implementation of the slot `logOutput()`, which is connected to the signal `readyReadStandardOutput()` and uses `readAllStandardOutput()` so that it pays attention only to `stdout`.

### EXAMPLE 17.3 src/logtail/logtail.cpp

```
[ ... ... ]

// tail sends its output to stdout.
void LogTail::logOutput() {
    QByteArray bytes = readAllStandardOutput();
    QStringList lines = QString(bytes).split("\n");
    foreach (QString line, lines) {
        emit logString(line);
    }
}
}
```

- 1. Slot called whenever there is input to read.

The use of signals eliminates the need for a read loop. When there is no more input to be read, the slot will no longer be called. Signals and slots make concurrent code much simpler to read, because they hide the event-handling and dispatching of code. Some client code is given in Example 17.4.

### EXAMPLE 17.4 src/logtail/logtail.cpp

```
[ . . . ]

int main (int argc, char *argv[]) {
    QApplication app(argc, argv);
    QStringList al = app.arguments();
    QTextEdit textEdit;
    textEdit.setWindowTitle("Debug");
    textEdit.setWindowTitle("logtail demo");
    QString filename;
    if (al.size() > 1) filename = al[1];
    LogTail tail(filename);
    tail.connect (&tail, SIGNAL(logString(const QString&)),
                  &textEdit, SLOT(append(const QString&)));
    textEdit.show();
    return app.exec();
}
```

- 1. Create object and starts process.

This application appends lines to the QTextEdit whenever they appear in the specified log file. To demonstrate the LogTail application, you need a text file that constantly grows as lines are added to it, such as some kind of active log file. If you can't find one, you can create one using a tool such as top, a utility available on a typical *nix host. Normally top, with no command-line arguments, produces a plain-text, formatted screen that lists, in descending order of resource usage, the 25 running processes that use the most system resources at the moment. The display starts with a summary of system usage specs, and the entire display is updated every few seconds. top continues until it is terminated by the user. In this example, we launch top with command-line arguments:

- -b, which puts it into batch mode so that we can redirect its output
- -d 1.0, which specifies the number of seconds between updates
- > topolog, which redirects output to the file topolog
- &, which runs top as a background process

After that, run the logtail example on the result file:

```
top -b -d 1.0 > topolog &
./logtail topolog
```

Figure 17.1 is a screenshot of the running program.

![](img/12fdd2321a174fc4308428425c32fe0d_540_0.png)

FIGURE 17.1 LogTail in Use

The demo runs until terminated, after which you must also kill the `top` job, whose [job number] and process ID were displayed just after it was launched. Using `bash`, you need only the job number (*1) to kill the job.

```
src/logtail> top -b -d 1.0 > toplog &
[1] 24209
src/logtail> ./logtail toplog
[> logtail was terminated here. ]
QProcess: Destroyed while process is still running.
src/logtail> kill 24209
src/logtail>
```

## 17.1.1 Processes and Environment

**Environment variables** are <name, value> string pairs that can be stored quite easily in a map or a hash table. The variable name must be a legal identifier and, by convention, it usually does not contain lowercase letters. Every running process has an **environment**, consisting of a collection of environment variables. Most programming languages support a way of getting and setting these variables.

Some environment variables that we are

- 1. **PATH**, a list of directories to search for executables (also dynamic link libraries (DLLs) on Windows).
- 2. **HOME**, the location of your home directory.
- 3. CPPLIBS, where the C++ Libraries from this book's source examples are installed.
- 4. HOSTNAME (*nix) or COMPUTERNAME (win32), which usually gives you the name of your machine.
- 5. USER (*nix) or USERNAME (Win32), which usually gives you the currently logged in user ID.

Environment variables and their values are generally set by the parent process. Programs that depend on specific variables or values are generally not portable but depend somehow on their parent process. Variables provide a convenient cross-language mechanism for communicating information between processes.

Operating system shells enable the user to set environment variables for a process and its future children. Here are some examples.

- Microsoft Windows desktop—Start -> Settings -> System -> Advanced -> Environment Variables gives you something like Figure 17.2.
- Microsoft Command Prompt—set VARIABLE=value and echo %VARIABLE%. Also see the setx command in newer versions of Windows.
- bash command-line—export VARIABLE=value and echo $VARIABLE

![](img/12fdd2321a174fc4308428425c32fe0d_541_0.png)

FIGURE 17.2 Windows Environment Variables

* http://www.distancecomp sci.com/dist/

Most programming languages support getting and setting environment variables, too, as shown here.

- C++ / Qt: `QProcess::environment()` and `setEnvironment()`.
- Python: `os.getenv()` and `os.putenv()`
- Java: `ProcessBuilder.environment()`
- C: `getenv()` and `putenv()` from `<cstdlib>` (see Appendix B, “Standard Headers”)

Changing the environment does not affect other processes that are already running. Environments are inherited from the parent process at process creation time.

Any program that you run is quite possibly a few levels deep in the process tree.

This is because the typical desktop operating system environment consists of many processes running concurrently. In Figure 17.3, indentation levels indicate the parent-child relationships. Processes that are at the same indentation level are siblings (i.e., children of the same parent). Figure 17.3 shows the lifetimes and the parent-child relationships between processes running on a typical KDE/Linux system while the environment example runs from konsole.

![](img/12fdd2321a174fc4308428425c32fe0d_542_0.png)

FIGURE 17.3 KDE/Linux Process Hierarchy

Whenever program A runs program B, A is the parent process of B. B inherits (a copy of) A's environment when B is created. Changes to B's environment from inside B affects only B and B's future children and are always invisible to A.

Example 17.5 demonstrates that the value given to setenv() is propagated to its child process.

### EXAMPLE 17.5 src/environment/setenv.cpp

```
#include <QCoreApplication>
#include <QTextStream>
#include <QProcess>
#include <QCoreApplication>
#include <QTextStream>
#include <QStringList>
#include <cstdlib>

class Fork : public QProcess {
public:
    Fork(QStringList argv = QStringList() ) {
        execute("environment", argv);
    }
    ~Fork() {
        waitForFinished();
    }
};

QTextStream cout(stdout);
int main(int argc, char* argv[]) {
    QCoreApplication qca(argc, argv);
    QStringList al = qca.arguments();
    al.removeAt(0);
    bool forkAt = contains("-f*");
    if(forkAt) {
        int i = al.indexOf("-f*");
        al.removeAt(i);
    }

    QStringList extraVars;
    if (al.count() > 0) {
        setenv("PENGUIN", al.first().toAscii(), true);
    }

    cout << " HOME=" << getenv("HOME") << endl;
  }
```
