```
{
    int height(0);
    const double inchesToMeters(0.0254);
    char ch('y');
    try                            // Outer try block
    {
        while('y' == ch || 'Y' == ch)
        {
            cout << "Enter a height in inches: ";
            cin >> height;         // Read the height to be
                                   // converted
            try                    // Inner try block in which
            {                      // exceptions may be thrown
                if(height > 100)
                    throw "Height exceeds maximum";   // Exception thrown
                if(height < 9)
                    throw height;                     // Exception thrown
                cout << static_cast<double>(height)*inchesToMeters
                     << " meters" << endl;
            }
            catch(const char aMessage[])             // start of catch block which
            {                                        // catches exceptions of type
                cout << aMessage << endl;            // const char[]
            }
            cout << "Do you want to continue(y or n)?";
            cin >> ch;
        }
    }
    catch(int badHeight)
    {
        cout << badHeight << " inches is below minimum" << endl;
    }
    return 0;
}
```

# How It Works

Here, there is a try block enclosing the while loop and an inner try block in which two different types of exception may be thrown. The exception of type const char[] is caught by the catch block for the inner try block, but the exception of type int has no catch handler associated with the inner try block; therefore, the catch handler in the outer try block is executed. In this case, the program ends immediately because the statement following the catch block is a return.

# Exception Handling in the MFC

This is a good point to raise the question of MFC and exceptions because they are used to some extent. If you browse the documentation that came with Visual C++ 2010, you may come across