Here is an example of a File RAII class that safely wraps a C-style file handle (std::FILE) and automatically closes the file when the RAII instance goes out of scope. The RAII class also provides get(), release(), and reset() member functions that behave similarly to the same member functions on certain Standard Library classes, such as std::unique_ptr. RAII classes usually disallow copy construction and copy assignment; hence, this implementation deletes those members.

```
import std;

class File final
{
public:
    explicit File(std::FILE* file) : m_file { file } { }
    ~File() { reset(); }

    // Prevent copy construction and copy assignment.
    File(const File& src) = delete;
    File& operator=(const File& rhs) = delete;

    // Allow move construction.
    File(File&& src) noexcept : m_file { std::exchange(src.m_file, nullptr) }
    { }

    // Allow move assignment.
    File& operator=(File&& rhs) noexcept
    {
        if (this != &rhs)
        {
            reset();
            m_file = std::exchange(rhs.m_file, nullptr);
        }
        return *this;
    }

    // get(), release(), and reset()
    std::FILE* get() const noexcept { return m_file; }

    [[nodiscard]] std::FILE* release() noexcept
    {
        return std::exchange(m_file, nullptr);
    }

    void reset(std::FILE* file = nullptr) noexcept
    {
        if (m_file) { std::fclose(m_file); }
        m_file = file;
    }

private:
    std::FILE* m_file { nullptr };
};
```

It can be used as follows:

```
File myFile { std::fopen("input.txt", "r*" ); }
```