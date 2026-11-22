returning an actual element. Once this is done (and I’ll show you how in an actual example in a second) the compiler can resolve a for-in loop, in which the target is our class and the individual elements must be of the same type of the current property of the enumerator.

Although it is not strictly necessary, it seems a good idea to implement the enumerator support class as a nested type (a language feature covered in Chapter 7) because it really makes no sense to use the specific type used for the enumeration by itself.

The following class, part of the TNumbersEnumerator application project, stores a range of numbers (a kind of abstract collection) and allows iterating over them. This is made possible by defining an enumerator, declared as nested type and returned by the GetEnumerator function:

```
type
  TNumbersRange = class
  public
    type
      TNumbersRangeEnum = class
      private
        nPos: Integer;
        frange: TNumbersRange;
      public
        constructor Create (aRange: TNumbersRange);
        function MoveNext: Boolean;
        function GetCurrent: Integer;
        property Current: Integer read GetCurrent;
      end;

    private
      FnStart: Integer;
      FnEnd: Integer;

    public
      function GetEnumerator: TNumbersRangeEnum;
      procedure set_nEnd(const Value: Integer);
      procedure set_nStart(const Value: Integer);

      property nStart: Integer
        read FnStart write set_nStart;
      property nEnd: Integer
        read FnEnd write set_nEnd;
    end;
```

The GetEnumerator method creates an object of the nested type that stores status information for iterating over the data.