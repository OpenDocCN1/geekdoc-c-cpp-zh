```
CBox boxes[] { CBox {8.0, 5.0, 2.0}, CBox {5.0, 4.0, 6.0}, CBox {4.0, 3.0, 3.0}};
 average(boxes, _countof(boxes)).showBox();
```

With the boxes array as the first argument to average(), the compiler will generate the specialized version of the template and call it here. The CBox object that is returned is used to call the showBox() member to output the dimensions.

Of course, you could define a function overload instead of a template specialization. So what difference would that make? If you use this function in a program, there is no difference between defining an overload and defining a specialization of the template. If you don't use it, there is a difference. A template will not be instantiated if you don't use it, whereas a function overload will always be compiled and included in the executable module. However, remember that templates are primarily intended for creating library facilities that will be reused in many applications, and not in one-off applications.

A specialization for a class template is defined in a similar manner. For example, you might specialize the CSamples class template with a single parameter to work with CBox objects like this:

```
template <>
class CSamples<CBox>
{
public:
    // Constructor definition to accept an array of sample boxes
    CSamples(const CBox boxes[], int count)
    {
        m_Next = count < maxSamples ? count : maxSamples; // Don't exceed the array
        for(int i {}; i < m_Next; i++)
            m_Boxes(i) = boxes[i]; // Store count samples
    }

    // Constructor to accept a single sample
    CSamples(const CBox& box)
    {
        m_Boxes[0] = box; // Store the sample
        m_Next = 1; // Next is free
    }

    CSamples() = default; // Default constructor

    // Function to add a box
    bool add(const CBox& box)
    {
        bool OK {m_Next < maxSamples}; // Indicates there is a free place
        if(OK)
        {
            m_Boxes[m_Next++] = box; // OK true, so store the box
            return OK;
        }
    }

    // Function to obtain maximum box
    CBox max() const
    {
        // Set first box as maximum
        CBox maxBox {m_Boxes[0]};

        for(int i {1}; i < m_Next; i++) // Check all the boxes
```