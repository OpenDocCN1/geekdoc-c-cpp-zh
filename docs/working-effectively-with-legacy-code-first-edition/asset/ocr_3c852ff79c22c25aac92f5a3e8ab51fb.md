```
if (inRange(trade.getDate())
    && validateDestination(trade.destination)
    && inHours(trade) {
    flag = true;
}

showMessage();
return flag;
}
...
```

If we need to make changes in our validation logic, we could be in trouble if we don't want to link UI-specific functions and classes into our test harness. Push Down Dependency is a good option in this case.

*Here is what the code would look like after Push Down Dependency:*

```
class OffMarketTradeValidator : public TradeValidator
{
protected:
    Trade& trade;
    bool flag;
    virtual void showMessage() = 0;

public:
    OffMarketTradeValidator(Trade& trade)
        : trade(trade), flag(false) {}

    bool isValid() const
    {
        if (inRange(trade.getDate())
            && validateDestination(trade.destination)
            && inHours(trade) {
            flag = true;
        }

        showMessage();
        return flag;
    }

    ...
};
```

```
class WindowsOffMarketTradeValidator
    : public OffMarketTradeValidator
{
protected:
    virtual void showMessage()
    {
        int status = AfxMessageBox(makeMessage(),
            MB_OKCANCELTRYAGNORE);
        if (status == IDRETRY) {
            SubmitDialog dlg(this);
            "Press okay if this is a valid trade";
            dlg.DoModal();
        }
```