```
pos_type pubseekpos(pos_type sp,
    ios_base::openmode which
    = ios_base::in | ios_base::out);
int pubsync();
// Get and put areas
// 27.6.3.3, get area
streampos_type in_avail();
int_type snextc();
int_type sbumpc();
int_type sgetc();
streampos_type sgetn(char_type* s, streamsize n);
// 27.6.3.2.4, putback
int_type sputbackc(char_type c);
int_type sungetc();
// 27.6.3.2.5, put area
int_type sputc(char_type c);
streampos_type sputn(const char_type* s, streamsize n);
protected:
basic_streambuf();
basic_streambuf(const basic_streambuf& rhs);
basic_streambuf& operator=(const basic_streambuf& rhs);
void swap(basic_streambuf& rhs);
// 27.6.3.3.2, get area access
char_type* eback() const;
char_type* gptr() const;
char_type* egptr() const;
void gbump(int n);
void setg(char_type* gbeg, char_type* gnext, char_type* gend);
// 27.6.3.3.3, put area access
char_type* pbase() const;
char_type* pptr() const;
char_type* epptr() const;
void pbump(int n);
void setp(char_type* pbeg, char_type* pend);
// 27.6.3.4, virtual functions
// 27.6.3.4.1, locales
virtual void imbue(const locale& loc);
// 27.6.3.4.2, buffer management and positioning
virtual basic_streambuf* setbuf(char_type* s, streamsize n);
virtual pos_type seekoff(off_type off, ios_base::seekdir way,
    ios_base::openmode which
    = ios_base::in | ios_base::out);
virtual pos_type seekpos(pos_type sp,
    ios_base::openmode which
    = ios_base::in | ios_base::out);
virtual int sync();
```