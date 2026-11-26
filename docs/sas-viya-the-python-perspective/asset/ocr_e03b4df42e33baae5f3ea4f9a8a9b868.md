# Chapter 3: The Fundamentals of Using Python with CAS

# Connecting to CAS

# Running CAS Actions

+   - Specifying Action Parameters

+   - CAS Action Results

+   - Working with CAS Action Sets

# Details

+   - Getting Help

+   - Dealing with Errors

+   - SWAT Options

+   - CAS Session Options

# Conclusion

The SAS SWAT package includes an object-oriented interface to CAS as well as utilities to handle results, format data values, and upload data to CAS. We have already covered the installation of SWAT in an earlier chapter, so let’s jump right into connecting to CAS.

There is a lot of detailed information about parameter structures, error handling, and authentication in this chapter. If you feel like you are getting bogged down, you can always skim over this chapter and come back to it later when you need more formal information about programming using the CAS interface.

# Connecting to CAS

In order to connect to a CAS host, you need some form of authentication. There are various authentication mechanisms that you can use with CAS. The different forms of authentication are beyond the scope of this book, so we use user name and password authentication in all of our examples. This