```
{
    cout << "Move constructor." << endl;
    m_Values[0] = std::move(value);    // Store the sample
    m_Next = 1;                        // Next is free
}
```

```
// Function to add a sample
template<typename T> bool CSamples<T>::add(const T& value)
{
    cout << "Add. << endl;
    bool OK (m_Next < maxSamples);    // Indicates there is a free place
    if(OK)
    {
        m_Values[m_Next++] = value;    // OK true, so store the value
        return OK;
    }
}
```

```
template<typename T> bool CSamples<T>::add(T&& value)
{
    cout << "Add move. << endl;
    bool OK (m_Next < maxSamples);    // Indicates there is a free place
    if(OK)
    {
        m_Values[m_Next++] = std::move(value);    // OK true, so store the value
        return OK;
    }
}
```

```
// Function to obtain maximum sample
template<typename T> T CSamples<T>::max() const
{
    T theMax (m_Values[0]);            // Set first sample as maximum
    for(int i (1); i < m_Next; ++i)    // Check all the samples
        if(theMax < m_Values[i])
            theMax = m_Values[i];        // Store any larger sample
    return theMax;
}
```

```
int main()
{
    CBox boxes[]                        // Create an array of boxes
    {
        CBox { 8.0, 5.0, 2.0 },        // Initialize the boxes...
        CBox { 5.0, 4.0, 6.0 },
        CBox { 4.0, 3.0, 3.0 }
    };
```

```
// Create the CSamples object to hold CBox objects
CSamples<CBox> myBoxes {boxes, _countof(boxes)};

CBox maxBox (myBoxes.max());            // Get the biggest box
cout << "The biggest box has a volume of "    // and output its volume
    << maxBox.volume() << endl;
```

```
CSamples<CBox> moreBoxes {CBox { 8.0, 5.0, 2.0 }};
moreBoxes.add(CBox { 5.0, 4.0, 6.0 });
moreBoxes.add(CBox { 4.0, 3.0, 3.0 });
cout << "The biggest Box has a volume of "
```