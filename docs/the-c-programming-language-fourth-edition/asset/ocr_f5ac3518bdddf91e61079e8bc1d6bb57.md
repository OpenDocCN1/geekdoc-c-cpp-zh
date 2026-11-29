+   - Arabic_Qatar.1256
+   - Basque.Spain.1252
+   - Chinese_Singapore.936
+   - English_United Kingdom.1252
+   - English_United States.1252
+   - French_Canada.1252
+   - Greek_Greece.1253
+   - Hebrew_Israel.1255
+   - Hindi_India.1252

ptg10564057

# Russian_Russia.1251

Microsoft uses a language name followed by a country name optionally followed by a code page number. A _code page_ is a named (or numbered) character encoding.

Most operating systems have ways of setting a default locale for a program. Typically, that is done through environment variables with names such as `LC_ALL`, `LC_COLLATE`, and `LANG`. Often, a locale suitable to the person using a system is chosen when that person first encounters a system.

For example, I would expect a person who configures a Linux system to use Argentine Spanish as its default setting will find `locale{"""}` to mean `locale{"es_AR"}`. However, these names are not standardized across platforms. So, to use named `locales` on a giv en system, a programmer must refer to system documentation and experiment.

It is generally a good idea to avoid embedding **locale** name strings in the program text. Mentioning a file name or a system constant in the program