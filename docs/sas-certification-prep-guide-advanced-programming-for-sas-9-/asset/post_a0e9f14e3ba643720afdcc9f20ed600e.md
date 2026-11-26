
| | 24 or 40 bytes OH | Obs 1 | Obs 2 | Obs 3 | Unused Space | 1 bit per Obs OH | Descriptor |
|---|---|---|---|---|---|---|---|
| Page 1 | 24 or 40 bytes OH | Obs 1 | Obs 2 | Obs 3 | Unused Space | 1 bit per Obs OH | Descriptor |
| Page 2 | 24 or 40 bytes OH | Obs 4 | Obs 5 | Obs 6 | Obs 7 | Unused Space | 1 bit per Obs OH |
| ... | ... | ... | ... | ... | ... | ... | ... |
| Page n | 24 or 40 bytes OH | Obs y | Obs z | Unused Space | | 1 bit per Obs OH | |

Note: In a 64-bit operating environment, each page has a 40-byte overhead. In a 32-bit operating environment, each page has a 24-byte overhead.

## Compressed Data File Structure

Compressed data files

- treat an observation as a single string of bytes by ignoring variable types and boundaries.
- collapse consecutive repeating characters and numbers into fewer bytes.
- contain a 24-byte overhead at the beginning of each page in a 32-bit operating environment or 40-byte overhead in a 64-bit operating environment.
- contain a 12-byte- or 24-byte-per-observation overhead following the page overhead. This space is used for deletion status, compressed length, pointers, and flags.

Each observation in a compressed data file can have a different length, which means that some pages in the data file can store more observations than others can. When an updated observation is larger than its original size, it is stored on the same data file page and uses available space. If not enough space is available on the original page, the observation is stored on the next page that has enough space, and a pointer is stored on the original page.

The image below depicts the structure of a compressed data file.

| | 24 or 40 bytes OH | 12 or 24 bytes per Obs OH | Unused Space | Obs 3 | Obs 2 | Obs 1 | Descriptor |
|---|---|---|---|---|---|---|---|
| Page 1 | 24 or 40 bytes OH | 12 or 24 bytes per Obs OH | Unused Space | Obs 3 | Obs 2 | Obs 1 | Descriptor |
| Page 2 | 24 or 40 bytes OH | 12 or 24 bytes per Obs OH | Unused Space | Obs 8 | Obs 7 | Obs 6 | Obs 5 | Obs 4 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| Page n | 24 or 40 bytes OH | 12 or 24 bytes per Obs OH | Unused Space | | Obs z | Obs y | Obs x |

Note: The overhead for each observation is 12 bytes per observation on 32-bit operating environments and 24 bytes per observation on 64-bit operating environments. The overhead for each page is 24 bytes in a 32-bit operating environment and 40 bytes in the 64-bit operating environment.

## Deciding Whether to Compress a Data File

Not all data files are good candidates for compression. Remember that in order for SAS to read a compressed file, each observation must be uncompressed. This requires more CPU resources than reading an uncompressed file. However, compression can be beneficial when the data file has one or more of the following properties:

- It is large.
- It contains many long character values.
- It contains many values that have repeated characters or binary zeros.
- It contains many missing values.
- It contains repeated values in variables that are physically stored next to one another.

In character data, the most frequently encountered repeated value is the blank. Long text fields, such as comments and addresses, often contain repeated blanks. Likewise, binary zeros are used to pad numeric values that can be stored in fewer bytes than are available in a particular numeric variable. This happens most often when you assign a small or medium-sized integer to an 8-byte numeric variable.

Note: If saving disk space is crucial, consider storing missing data as a small integer, such as 0 or 9, rather than as a SAS missing value. Small integers can be compressed more than SAS missing values can.

A data file is *not* a good candidate for compression if it has

- few repeated characters
- small physical size
- few missing values
- short text strings.

Next, look at how to compress a data file.

## The COMPRESS= System Option and the COMPRESS= Data Set Option

To compress a data file, you use either the COMPRESS= data set option or the COMPRESS= system option. You use the COMPRESS= system option to compress all data files that you create during a SAS session. Similarly, you use the COMPRESS= data set option to compress an individual data file.

General form, COMPRESS= system option:
OPTIONS COMPRESS= NO | YES | CHAR | BINARY;

where
NO
is the default setting, which does not compress the data set.
CHAR OR YES
uses the Run Length Encoding (RLE) compression algorithm, which compresses repeating consecutive bytes such as trailing blanks or repeated zeros.
BINARY
uses Ross Data Compression (RDC), which combines run-length encoding and sliding-window compression.

CAUTION:
If you set the COMPRESS= system option to a value other than NO, SAS compresses every data set that is created during the current SAS session, including temporary data sets in the Work library. Although this might conserve data storage space, it will also use greater amounts of other resources.

General form, COMPRESS= data set option:
DATA SAS-data-set (COMPRESS= NO | YES | CHAR | BINARY);

where
SAS-data-set
specifies the data set that you want to compress.
NO
is the default setting, which does not compress the data set.
CHAR OR YES
uses the Run Length Encoding (RLE) compression algorithm, which compresses repeating consecutive bytes such as trailing blanks or repeated zeros.
BINARY
uses Ross Data Compression (RDC), which combines run-length encoding and sliding-window compression.

Note: The COMPRESS= data set option overrides the COMPRESS= system option.

The YES or CHAR setting for the COMPRESS= option uses the RLE compression algorithm. RLE compresses observations by reducing repeated consecutive characters (including blanks) to two-byte or three-byte representations. Therefore, RLE is most often useful for character data that contains repeated blanks. The YES or CHAR setting is also good for compressing numeric data in which most of the values are zero.

The BINARY setting for the COMPRESS= option uses RDC, which combines run-length encoding and sliding-window compression. This method is highly effective for compressing medium to large blocks of binary data (numeric variables).

A file that has been compressed using the BINARY setting of the COMPRESS= option takes significantly more CPU time to uncompress than a file that was compressed with the YES or CHAR setting. BINARY is more efficient with observations that are several hundred bytes or more in length. BINARY can also be very effective with character data that contains patterns rather than simple repetitions.

When you create a compressed data file, SAS compares the size of the compressed file to the size of the uncompressed file of the same page size and record count. Then SAS writes a note to the log indicating the percentage of reduction that is obtained by compressing the file.

When you use either of the COMPRESS= options, SAS calculates the size of the overhead that is introduced by compression as well as the maximum size of an observation in the data set that you are attempting to compress. If the maximum size of the observation is smaller than the overhead that is introduced by compression, SAS disables compression, creates an uncompressed data set, and issues a warning message stating that the file was not compressed.

Once a file is compressed, the setting is a permanent attribute of the file. In order to change the setting to uncompressed, you must re-create the file.

CAUTION: Compression of observations is not supported by all SAS engines. See the SAS documentation for the COMPRESS= data set option for more information.

## Example

The data set Company.Customer contains demographic information about a retail company's customers. The data set includes character variables such as Customer_Name, Customer_FirstName, Customer_LastName, and Customer_Address. These character variables have the potential to contain many repeated blanks in their values. The following program will create a compressed data set named Company.Customers_Compressed from Company.Customer even if the COMPRESS= system option is set to NO.

```
data company.customer_compressed (compress=char);
set company.customer;
run;
```

SAS writes a note to the SAS log about the compression of the new data set, as shown below.

## Table 21.3 SAS Log

```
NOTE: There were 89954 observations read from the data set COMPANY.CUSTOMER.
NOTE: The data set COMPANY.CUSTOMER_COMPRESSED has 89954 observations and 11 variables.
NOTE: Compressing data set COMPANY.CUSTOMER_COMPRESSED decreased size by 32.81 percent.
Compressed is 991 pages; uncompressed would require 1475 pages.
NOTE: DATA statement used (Total process time) :
real time 3.90 seconds
cpu time 0.96 seconds
```

Now that you have seen how to create a compressed data set, look at working with compressed data sets. In general, you use a compressed data set in your programs in the same way that you would use an uncompressed data set. However, there are two options that relate specifically to compressed data sets.
