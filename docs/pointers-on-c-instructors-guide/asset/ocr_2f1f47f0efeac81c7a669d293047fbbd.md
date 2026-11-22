6. Having the flexibility to choose how to print values that have more than one legal output is convenient! This solution uses a recursive helper function to do the work. The magnitude table is for a 32-bit machine and will have to be expanded for machines with larger integers. It is not unreasonable to require the caller to make the buffer large enough, as the maximum possible length of the output is easily calculated.

```
/*
 * Convert a numeric value to words.
 */
static char *digits[] = {
    "", "ONE ", "TWO ", "THREE ", "FOUR ", "FIVE ", "SIX ", "SEVEN ",
    "EIGHT ", "NINE ", "TEN ", "ELEVEN ", "TWELVE ", "THIRTEEN ",
    "FOURTEEN ", "FIFTEEN ", "SIXTEEN ", "SEVENTEEN ", "EIGHTEEN ",
    "NINETEEN "
};

static char *tens[] = {
    "", "", "TWENTY ", "THIRTY ", "FORTY ", "FIFTY ", "SIXTY ", "SEVENTY ",
    "EIGHTY ", "NINETY "
};

static char *magnitudes[] = {
    "", "THOUSAND ", "MILLION ", "BILLION "
};

/*
 * Convert the last 3-digit group of amount to words. Amount is the value
 * to be converted, buffer is where to put the words, and magnitude is the
 * name of the 3-digit group we're working on.
 */
static void
do_one_group( unsigned int amount, char *buffer, char **magnitude )
{
    int     value;

/*
 * Get all the digits beyond the last three. If we have any value
 * there, process those digits first. Note that they are in the next
 * magnitude
 */
    value = amount / 1000;
    if ( value > 0 )
        do_one_group( value, buffer, magnitude + 1 );

/*
 * Now process this group of digits. Any hundreds?
 */
    amount %= 1000;
    value = amount / 100;
    if ( value > 0 ) {
```