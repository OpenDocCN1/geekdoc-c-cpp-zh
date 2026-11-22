```
OnigRegex regex;
OnigErrorInfo einfo;
OnigRegion *region;
UChar* pattern = (UChar* )"\bПривет\b"; // matches the word "Привет" (Russian for "Hello")
as a whole word
UChar* str = (UChar* )"Here is text in Russian: Привет, это пример использования
регулярных выражений с UTF-8 в С.";
OnigEncoding use_encodings[] = { ONIG_ENCODING_UTF8 };
onig_initialize(use_encodings, sizeof(use_encodings)/sizeof(use_encodings[0]));
int r = onig_new(&regex, pattern, pattern + strlen((char* )pattern),
ONIG_OPTION_DEFAULT, ONIG_ENCODING_UTF8,
ONIG_SYNTAX_DEFAULT, &einfo);
if (r != ONIG_NORMAL) {
char s[ONIG_MAX_ERROR_MESSAGE_LEN];
onig_error_code_to_str((UChar* )s, r, &einfo);
fprintf(stderr, "ERROR: %s\n", s);
return -1;
}
region = onig_region_new();
r = onig_search(regex, str, str + strlen((char* )str), str, str + strlen((char* )str),
region, ONIG_OPTION_NONE);
if (r >= 0) {
int i;
fprintf("Match at %d\n", r);
for (i = 0; i < region->num_regs; i++) {
UChar* start = str + region->beg[i];
UChar* end = str + region->end[i];
fprintf("%d: (%d-%d): ", i, region->beg[i], region->end[i]);
while (start < end) fprintf("%c", *start++);
fprintf("\n");
}
}
else if (r == ONIG_MISMATCH) {
```