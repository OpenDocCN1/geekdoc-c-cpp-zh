```
public func heroHitDiamond(diamond:Diamond) {
    hero.cancelMove()
    diamond.removeFromParent()
    diamonds.removeAtIndex(diamonds.indexOf(diamond)!)
    if diamonds.count == 0 {
        print("win level")
    }
}
```