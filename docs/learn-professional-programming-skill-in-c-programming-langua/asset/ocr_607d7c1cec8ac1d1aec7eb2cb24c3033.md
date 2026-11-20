| Constant | Description |
| :--- | :--- |
| O_APPEND | This constant value is used to add new text to the end of the previous existing text in the file. |
| O_BINARY | This constant value opens a file in a binary mode. |
| O_CREAT | This constant value is used to create a new file on the disk. If the file already exists then it does not perform any task. |
| O_RDONLY | This constant value opens a file for reading only. |
| O_RDWR | This constant value opens a file for both the reading and writing. |
| O_WRONLY | This constant value opens a file for writing only. |
| O_TEXT | This constant value opens a file in the text mode. |
| O_TRUNC | This constant value opens a file with truncate. If the file already exists then its length is truncated to 0 and the file attribute remains unchanged. |
| O_EXCL | This constant value is used with the O_CREAT constant value. If we use this constant value with the O_CREAT constant to create a new file then first it checks the file either the file is already exist or not, if the file is already exist then it returns an error message. |
| O_DENYALL | This constant value is used to restrict a file for both the reading and writing. This constant value actually locks a specified file for both the reading and writing. |
| O_DENYNONE | This constant value is used to allow a file for both the writing and reading access. |
| O_DENYWRITE | This constant value is used to restrict a file for writing access. When we use this constant value then we cannot write any text in a specified file. |
| O_DENYREAD | This constant value is used to restrict a file for reading access. When we use this constant value then we cannot read a specified file. |