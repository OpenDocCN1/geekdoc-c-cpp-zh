```
```python
first_four_bytes=file.read(4)
if first_four_bytes in signature:
    print("JPEG found.")
    else: print("This is not a JPEG file.")
    print first_four_bytes
    print binascii.hexlify(first_four_bytes)
    second=file.read(1)
while (ord(second) !=0xDA):
    while (ord(second) !=0xFF): second=file.read(1)
    while (ord(second) ==0xFF): second=file.read(1)
    if (ord(second) >=0xC0 and ord(second) <=0xC3):
        print binascii.hexlify(file.read(3))
        print struct.unpack('>HH',file.read(4))
```
```

# ### 4.1.11 Summary

At this point, you have the ability to program just about anything using a structured top down method. Python works best as a higher level programming language and is not a practical language to work at a low level with large binary data. The binary example in this section will only be used as a reference and will not be discussed or used later in this book due to the complexity.

# ### 4.1.12 Exercises

+   - Write two files. A library function to open and parse your file searching for the quantity of python in the sample file below. Create another file to import that library and print out lines (3-6), and replace every instance of keyword 'python'.

Sample file:

I love python
I will master python
python is the greatest
python pays big money
python will set you free
I will make a python script
python will be my future
All my programs will be replaced with python
only python
python python