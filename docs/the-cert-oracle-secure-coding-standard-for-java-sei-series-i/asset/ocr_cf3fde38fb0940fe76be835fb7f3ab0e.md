# Chapter 13 Thread-Safety Miscellaneous (TSM) 441

+   Rules 441

+   Risk Assessment Summary 441

+   TSM00-J. Do not override thread-safe methods with methods that are not thread-safe 442

+   TSM01-J. Do not let the this reference escape during object construction 445

+   TSM02-J. Do not use background threads during class initialization 454

+   TSM03-J. Do not publish partially initialized objects 459

# Chapter 14 Input Output (FIO) 467

+   Rules 467

+   Risk Assessment Summary 468

+   FIO00-J. Do not operate on files in shared directories 468

+   FIO01-J. Create files with appropriate access permissions 478

+   FIO02-J. Detect and handle file-related errors 481

+   FIO03-J. Remove temporary files before termination 483

+   FIO04-J. Close resources when they are no longer needed 487

+   FIO05-J. Do not expose buffers created using the wrap() or duplicate() methods to untrusted code 493

+   FIO06-J. Do not create multiple buffered wrappers on a single InputStream 496

+   FIO07-J. Do not let external processes block on input and output streams 500

+   FIO08-J. Use an int to capture the return value of methods that read a character or byte 504

+   FIO09-J. Do not rely on the write() method to output integers outside the range 0 to 255 507

+   FIO10-J. Ensure the array is filled when using read() to fill an array 509

+   FIO11-J. Do not attempt to read raw binary data as character data 511

+   FIO12-J. Provide methods to read and write little-endian data 513

+   FIO13-J. Do not log sensitive information outside a trust boundary 516

+   FIO14-J. Perform proper cleanup at program termination 519

# Chapter 15 Serialization (SER) 527

+   Rules 527

+   Risk Assessment Summary 528