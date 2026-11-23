but keep in mind that other candidates are facing the same questions and it's one of the few metrics available to a recruiter.

The find-the-bug style of questions is popular among interviewers and course instructors alike. You will be presented with some nonsense code and asked to point out its flaws. Interviewers struggle to find quantitative ways to analyze candidates, and this is one of the few ways to do it. In general, your approach should be to read each line of code and voice your concerns, brainstorming aloud. The types of bugs can fall into these categories:

+   Syntax errors: These are rare; interviewers know you can find compile-time bugs with a compiler.

+   Memory problems: These include problems such as leaks and double deletion.

+   “You wouldn't do that” problems: This category includes things that are technically correct but are not recommended. For example, you wouldn't use C-style character arrays; you would use std::string instead.

+   Style errors: Even if the interviewer doesn't count it as a bug, point out poor comments or variable names.

Here's a find-the-bug problem that demonstrates each of these areas:

```
class Buggy
{
    Buggy(int param);
    ~Buggy();
    double fjord(double val);
    int fjord(double val);
protected:
    void turtle(int i = 7, int j);
    int param;
    double *mGraphicDimension;
};

Buggy::Buggy(int param)
{
    param = param;
    mGraphicDimension = new double;
}

Buggy::~Buggy()
{
}

double Buggy::fjord(double val)
{
    return val * param;
}

int Buggy::fjord(double val)
{
    return (int)fjord(val);
}
```