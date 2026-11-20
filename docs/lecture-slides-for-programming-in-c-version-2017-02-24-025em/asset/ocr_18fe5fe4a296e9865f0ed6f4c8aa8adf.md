+   • consider *istream* or *ostream* object *s*

+   • !*s* is equivalent to *s*.fail()

+   • **bool**(*s*) is not equivalent to *s*.good()

+   • *s*.good() is not the same as !*s*.fail()

+   • do not use *good* as opposite of *fail* since this is wrong