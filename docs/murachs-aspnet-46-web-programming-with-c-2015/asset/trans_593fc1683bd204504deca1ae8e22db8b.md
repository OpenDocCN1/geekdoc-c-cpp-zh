

## 万圣节数据库中的 Products 表

| ProductID | Name | ShortDescription... | LongDescription | CategoryID | ImageFile | UnitPrice | OnHand |
|---|---|---|---|---|---|---|---|
| arm01 | Freddie Arm | Life-size Freddy... | This arm will gi... | props | arm1.jpg | 20.9500 | 200 |
| bats01 | Flying Bats | Bats flying in fr... | Bats flying in fr... | props | cool1.jpg | 69.9900 | 25 |
| bl01 | Black Light | Black light with... | Create that cree... | fx | blacklight1.jpg | 19.9900 | 200 |
| cat01 | Deranged Cat | 20" Ugly cat | This cat provid... | props | cat1.jpg | 19.9900 | 45 |
| fog01 | Fog Machine | 600W Fog mac... | The perfect fog... | fx | fog1.jpg | 34.9900 | 100 |
| fogj01 | Fog Juice (1qt) | 1 qt Bottle of fo... | Fill up your fog ... | fx | fogjuice1.jpg | 9.9900 | 500 |
| frank01 | Frankenstein | Frankenstein co... | Have all your fri... | costumes | frank1.jpg | 39.9900 | 100 |
| fred01 | Freddie | Freddie Krueger... | The ultimate in ... | masks | freddy1.jpg | 29.9900 | 50 |
| head01 | Michael Head | Mini Michael M... | For classic horr... | props | head1.jpg | 29.9900 | 100 |
| head02 | Saw Head | Jigsaw head sca... | Perfect for getti... | props | head2.jpg | 29.9900 | 100 |
| hippie01 | Hippie | Women's hippie... | Share the peace... | costumes | hippie1.jpg | 79.9900 | 40 |
| jar01 | Jar Jar | Jar Jar Binks | Meesa happy t... | costumes | jarjar1.jpg | 59.9900 | 25 |
| martian01 | Martian | Martian costume | Now includes a... | costumes | martian1.jpg | 69.9900 | 100 |
| mum01 | Mummy | Mummy mask | All wrapped up ... | masks | mummy1.jpg | 39.9900 | 30 |
| pow01 | Austin Powers | Austin Powers ... | Be the most sh... | costumes | powers1.jpg | 79.9900 | 25 |
| rat01 | Ugly Rat | 16" Rat | This guy is sure... | props | rat1.jpg | 14.9900 | 75 |
| rat02 | Uglier Rat | 20" Rat | Yuch! This one ... | props | rat2.jpg | 19.9900 | 50 |
| skel01 | Life-size Skeleton | Life-size plastic ... | This blown plas... | props | skel1.jpg | 14.9500 | 10 |
| skullfog01 | Skull Fogger | 2,800 cubic foo... | This fogger put... | fx | skullfog1.jpg | 39.9500 | 50 |
| str01 | Mini-strobe | Black mini stro... | Perfect for crea... | fx | strobe1.jpg | 13.9900 | 200 |
| super01 | Superman | Superman cost... | Look, up in the ... | costumes | superman1.jpg | 39.9900 | 100 |
| tlm01 | T&L Machine | Thunder & Lig... | Flash! Boom! Cr... | fx | tlm1.jpg | 99.9900 | 10 |
| vader01 | Darth Vader Ma... | The legendary ... | OBI has taught... | masks | vader1.jpg | 19.9900 | 100 |

## 概念

- 关系数据库使用表来存储和操作数据。每个表由一个或多个记录（或行）组成，这些记录包含单个条目的数据。每行包含一个或多个字段（或列），每个列代表一个数据项。
- 大多数表包含一个主键，用于唯一标识表中的每一行。主键通常由单个列组成，但也可以由两个或多个列组成。如果主键使用两个或多个列，则称为复合主键。
- 除了主键之外，某些数据库管理系统允许你定义一个或多个非主键。在 SQL Server 中，这些键称为唯一键，并使用唯一键约束实现。与主键一样，非主键也唯一标识表中的每一行。
- 表还可以定义一个或多个索引。索引提供了一种基于特定列中的值高效访问表中数据的方法。索引会为表的主键和非主键自动创建。

## 数据库中表之间的关系

关系数据库中的表可以通过特定列中的值与其他表关联。图 12-2 所示的两个表说明了这一概念。在此，Categories 表中的每一行与 Products 表中的一行或多行相关。这称为一对多关系。

通常，关系存在于一个表的主键与另一个表的外键之间。外键只是一个表中引用另一个表主键的一个或多个列。在 SQL Server 中，关系也可以存在于一个表的唯一键与另一个表的外键之间。

虽然一对多关系是最常见的，但两个表也可以具有一对一或多对多关系。如果一个表与另一个表具有一对一关系，则两个表的数据可以存储在一个表中。因此，一对一关系很少使用。

相比之下，多对多关系通常通过使用一个中间表（称为链接表）来实现，该链接表与多对多关系中的两个表都具有一对多关系。换句话说，多对多关系通常可以分解为两个一对多关系。

## Categories 和 Products 表之间的关系

| CategoryID | ShortName | LongName |
|---|---|---|
| costumes | Costumes | Costumes |
| fx | FX | Special Effects |
| masks | Masks | Masks |
| props | Props | Props |
| NULL | NULL | NULL |

| ProductID | Name | ShortDescription... | LongDescription | CategoryID | ImageFile | UnitPrice | OnHand |
|---|---|---|---|---|---|---|---|
| arm01 | Freddie Arm | Life-size Freddy... | This arm will gi... | props | arm1.jpg | 20.9500 | 200 |
| bats01 | Flying Bats | Bats flying in fr... | Bats flying in fr... | props | cool1.jpg | 69.9900 | 25 |
| bl01 | Black Light | Black light with... | Create that cree... | fx | blacklight1.jpg | 19.9900 | 200 |
| cat01 | Deranged Cat | 20" Ugly cat | This cat provid... | props | cat1.jpg | 19.9900 | 45 |
| fog01 | Fog Machine | 600W Fog mac... | The perfect fog... | fx | fog1.jpg | 34.9900 | 100 |
| fogj01 | Fog Juice (1qt) | 1 qt Bottle of fo... | Fill up your fog ... | fx | fogjuice1.jpg | 9.9900 | 500 |
| frank01 | Frankenstein | Frankenstein co... | Have all your fri... | costumes | frank1.jpg | 39.9900 | 100 |
| fred01 | Freddie | Freddie Krueger... | The ultimate in ... | masks | freddy1.jpg | 29.9900 | 50 |
| head01 | Michael Head | Mini Michael M... | For classic horr... | props | head1.jpg | 29.9900 | 100 |
| head02 | Saw Head | Jigsaw head sca... | Perfect for getti... | props | head2.jpg | 29.9900 | 100 |
| hippie01 | Hippie | Women's hippie... | Share the peace... | costumes | hippie1.jpg | 79.9900 | 40 |
| jar01 | Jar Jar | Jar Jar Binks | Meesa happy t... | costumes | jarjar1.jpg | 59.9900 | 25 |
| martian01 | Martian | Martian costume | Now includes a... | costumes | martian1.jpg | 69.9900 | 100 |
| mum01 | Mummy | Mummy mask | All wrapped up ... | masks | mummy1.jpg | 39.9900 | 30 |
| pow01 | Austin Powers | Austin Powers ... | Be the most sh... | costumes | powers1.jpg | 79.9900 | 25 |
| rat01 | Ugly Rat | 16" Rat | This guy is sure... | props | rat1.jpg | 14.9900 | 75 |
| rat02 | Uglier Rat | 20" Rat | Yuch! This one ... | props | rat2.jpg | 19.9900 | 50 |
| skel01 | Life-size Skeleton | Life-size plastic ... | This blown plas... | props | skel1.jpg | 14.9500 | 10 |
| skullfog01 | Skull Fogger | 2,800 cubic foo... | This fogger put... | fx | skullfog1.jpg | 39.9500 | 50 |
| str01 | Mini-strobe | Black mini stro... | Perfect for crea... | fx | strobe1.jpg | 13.9900 | 200 |
| super01 | Superman | Superman cost... | Look up in the ... | costumes | superman1.jpg | 39.9900 | 100 |
| tlm01 | T&L Machine | Thunder & Lig... | Flash! Boom! Cr... | fx | tlm1.jpg | 99.9900 | 10 |
| vader01 | Darth Vader Ma... | The legendary ... | OBI has taught... | masks | vader1.jpg | 19.9900 | 100 |

## 概念

- 关系数据库中的表通过其键列相互关联。例如，CategoryID 列用于关联上述的 Categories 和 Products 表。Products 表中的 CategoryID 列称为 *外键*，因为它标识 Categories 表中的相关行。
- 通常，外键对应相关表中的主键。然而，在 SQL Server 中，外键也可以对应相关表中的唯一键。
- 当两个表通过外键相关联时，带有外键的表称为 *外键表*，带有主键的表称为 *主键表*。
- 数据库中表之间的关系对应于它们所表示的实体之间的关系。最常见的关系类型是 *一对多* 关系，如 Categories 和 Products 表所示。一个表也可以与另一个表具有 *一对一关系* 或 *多对多关系*。

