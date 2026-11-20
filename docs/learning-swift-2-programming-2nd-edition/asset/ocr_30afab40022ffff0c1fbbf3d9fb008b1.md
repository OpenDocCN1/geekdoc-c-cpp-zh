```
class Candianizer{
    subscript(sentence:String) -> String {
        return sentence + " ay!"
    }
}
var candianizer = Candianizer()
candianizer["Today is a good day"] //Today is a good day ay!
```