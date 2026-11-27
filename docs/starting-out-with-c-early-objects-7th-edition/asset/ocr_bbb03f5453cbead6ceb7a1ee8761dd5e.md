```
class ItemBin

private
    string description;    // item name
    int qty;               // quantity of items

public:                    // in this bin

    ItemBin (string d = "Empty", int q = 0)  // 2-parameter constructor
    // description = d; qty = q;              // with default values

    /* It will also have the following public member functions. They will
       // be used by the BinManager class, not the client program. They
       void setDescription(string d)
       void setQuantity(int q)
       void setQty(int q)
       int getQty()
    }
```

```
class BinManager
private:
    ItemBin bin[30];       // Array of ItemBin objects
    int numBins;           // Number of bins
                            // currently in use
public:
    BinManager()           // Default constructor
    { numBins = 0; }
    BinManager(int size, string d[], int q[]) // 2-parameter constructor
    { /* Recieves number of bins in use and parallel arrays of item names
       // and quantities. Use this info. to store values in the elements
       // of the bin array. Remember, these elements are ItemBin objects.
       */
    }
    /* The class will also have the following public member functions:
    string getDescription(int index)  // Returns name of one item
    int getQuantity(int index)        // Returns quantity of one item
    string displayAllBins()           // Returns string having one line
                                      // for each item
    bool addItem(int binIndex, int q) // Adds q items to bin if the
                                      // action was true and false
    bool removeItem(int binIndex, int q) // If it could not be done-
                                      // see validation information
    }
```

# Client Program

Once you have created these two classes, write a