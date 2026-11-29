Copy [b:e) to out,
searching for the regex pattern pat;
when a match for pat is found,
copy it to out using the format fmt
controlled by flags;
fmt can be a basic_string or a C-style string
out=regex_replace(out,b,e ,pat,fmt)
out=reg_ex_replace(out,b,e ,pat,fmt,
ptg10564057
regex_constants::match_defaults)
s=regex_replace(x,pat,fmt,flags)
Copy x to s,
searching for the regex pattern pat;
when a match for pat is found
copy it to s using the format fmt
controlled by flags;
x can be a basic_string or a C-style string;
fmt can be a basic_string or a C-style string
s=regex_replace(x,pat,fmt) s=regex_replace(x,pat,fmt,
regex_constants::match_defaults)