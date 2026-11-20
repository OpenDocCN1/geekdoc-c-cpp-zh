identify it later. I renamed the plain gray tile to tile_1. I renamed the ghost to tile_b for bad guy, or you could do tile_g for ghost. I renamed the diamond to tile_d for diamond, and the hero to tile_h for hero.

Finally, we can add the code for our load method, which will load the tiles on the screen based on the level data:

Click here to view code image

```
```swift
private func load(levelNumber level:Int) {
    // remove all the tiles first
    main.removeAllChildren()

    var reuseTile:SKSpriteNode!
    var start = CGPoint(x: 0, y: 0)
    start.x = ((CGFloat (Start(levels[level][0]).characters.count) *
    tileSize.width / 2.0) * -1.0
    start.y = ((CGFloat (levels[level].count) * tileSize.height) / 2.0) * -1.0
    for (rowIndex, row) in levels[level].enumerate() {
        for (columnIndex, tile) in Array(row.characters).enumerate() {
            let thisTile = String(tile)
            let texture = SKTextureAtlas.textureNamed("tile_\(thisTile)")
            switch thisTile {
                case "0":
                    continue
                case "h":
                    reuseTile = Hero(texture: texture, color:
                    SKColor.clearColor(), size: texture.size())
                    hero = reuseTile as! Hero
                case "b":
                    reuseTile = Ghost(texture: texture, color:
                    SKColor.clearColor(), size: texture.size())
                    ghosts.append(reuseTile as! Ghost)
                case "d":
                    reuseTile = Diamond(texture: texture, color:
                    SKColor.clearColor(), size: texture.size())
                    diamonds.append(reuseTile as! Diamond)
                default:
                    reuseTile = Tile(texture: texture, color:
                    SKColor.clearColor(), size: texture.size())
                    tiles.append(reuseTile)
                }
                if thisTile == "0" {
                    continue
                }

                reuseTile.position = CGPoint(
                    x: start.x + CGFloat(columnIndex) * tileSize.width,
                    y: start.y + CGFloat(rowIndex) * tileSize.height
                )
                reuseTile.name = thisTile
                tiles.append(reuseTile)
                main.addChild(reuseTile)
            }
        }
    }
}
```
```

I know there is a lot of code here, but what this method does is fairly straightforward. Most of the code is taken up in a giant switch statement, which decides which tile to put down. Let's break this code apart and figure out what it does.