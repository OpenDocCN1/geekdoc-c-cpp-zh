```
extern int db_update(int, struct DFHItem *);

void account_update(
    int account_no, struct DHLsRecord *record, int activated)
{
    if (activated) {
        if (record->dateStamped && record->quantity > MAX_ITEMS) {
            db_update(account_no, record->item);
        } else {
            db_update(account_no, record->backup_item);
        }
    }

    db_update(MASTER_ACCOUNT, record->item);
}
```

We can use preprocessing seams to replace the calls to db_update. To do this, we can introduce a header file called localdefs.h.

```
#include <DFHItem.h>
#include <DHLsRecord.h>

extern int db_update(int, struct DFHItem *);

#include "localdefs.h"

void account_update(
    int account_no, struct DHLsRecord *record, int activated)
{
    if (activated) {
        if (record->dateStamped && record->quantity > MAX_ITEMS) {
            db_update(account_no, record->item);
        } else {
            db_update(account_no, record->backup_item);
        }
    }

    db_update(MASTER_ACCOUNT, record->item);
}
```

Within it, we can provide a definition for db_update and some variables that will be helpful for us:

```
#ifdef TESTING
...
struct DFHItem *last_item = NULL;
int last_account_no = -1;

#define db_update(account_no, item)\
    {{last_item = (item); last_account_no = (account_no);}}
...
#endif
```