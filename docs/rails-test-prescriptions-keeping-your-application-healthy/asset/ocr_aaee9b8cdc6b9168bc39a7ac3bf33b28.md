the practical difference between the two measures is usually not all that great on real code, and line coverage is about a jillion times easier to calculate. Also, 100 percent is 100 percent either way. I submit that if you are deeply concerned about the difference between branch and code coverage in your app, you have bigger problems than your code coverage.

Still, there are some odd artifacts from Rcov’s use of line coverage. The most potentially annoying is for fans of single-line if statements or post-statement if clauses, as follows:

```
return nil if x
if x then 3 else 2 end
```

Rcov will happily mark the entire line as covered, whether or not the if statement is actually tested in both true and false states. Again, this is more an annoyance than a life-or-death concern. I absolutely would not recommend adjusting your code style to accommodate Rcov, but it is something to keep an eye on.

# 16.2 Installing Rcov

Like so many things in life, installing Rcov is at least 10 percent more complicated than it should be. You download the gem normally but then need to install a native extension that allows Rcov to run quickly. Without the extension, Rcov pretty much runs in geologic time: instrumenting for code coverage is a slow process.

As I write this, the current, live official version of the Rcov gem is a fork of the original gem maintained by Relevance, a leading Rails consulting shop. As far as http://www.rubygems.org is concerned, the Relevance version is now the canonical version of Rcov. To install the gem, do this:

```
$ sudo gem install rcov
```

If you have not been able to download a binary, once Rcov has been installed as a gem, you must compile the native binary that allows Rcov to run quickly enough to actually be useful. Those of you who are not Windows users need to navigate in the command terminal to the Rcov gem directory (the exact directory will depend on your system; for a native Mac OS X installation, it’s /Library/Ruby/Gems/1.8/gems/rcov-[VERSION]) and run the following:

```
$ sudo ruby setup.rb
```