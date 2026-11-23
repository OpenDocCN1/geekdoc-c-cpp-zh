The ArticleCitations class definition looks like this:

```
```cpp
class ArticleCitations
{
    public:
    ArticleCitations(std::string_view fileName);
    virtual ~ArticleCitations() {}
    ArticleCitations(const ArticleCitations& src);
    ArticleCitations& operator=(const ArticleCitations& rhs);

    std::string_view getArticle() const { return mArticle; }
    int getNumCitations() const { return mNumCitations; }
    std::string_view getCitation(int i) const { return mCitations[i]; }

    private:
    void readFile(std::string_view fileName);
    void copy(const ArticleCitations& src);

    std::string mArticle;
    std::string* mCitations;
    int mNumCitations;
};
```
```

The implementation is as follows. Keep in mind that this program is buggy! Don't use it verbatim or as a model.

```
```cpp
ArticleCitations::ArticleCitations(string_view fileName)
    : mCitations(nullptr), mNumCitations(0)
{
    // All we have to do is read the file.
    readFile(fileName);
}

ArticleCitations::ArticleCitations(const ArticleCitations& src)
{
    copy(src);
}

ArticleCitations& ArticleCitations::operator=(const ArticleCitations& rhs)
{
    // Check for self-assignment.
    if (this == &rhs) {
        return *this;
    }

    // Free the old memory.
    delete [] mCitations;

    // Copy the data
    copy(rhs);

    return *this;
}

void ArticleCitations::copy(const ArticleCitations& src)
{
    // Copy the article name, author, etc.
    mArticle = src.mArticle;

    // Copy the number of citations
    mNumCitations = src.mNumCitations;

    // Allocate an array of the correct size
```
```