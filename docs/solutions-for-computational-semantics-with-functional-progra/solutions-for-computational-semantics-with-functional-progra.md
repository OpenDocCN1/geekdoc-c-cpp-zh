# 函数式编程 计算语义学的解决方案






## 第1章练习题解答

1.1 对于10个事实，有 $2^{10} = 1024$ 种可能性。一般来说，$n$ 个事实产生 $2^n$ 种可能性。每增加一个事实，可能性集合就会翻倍。命题逻辑的表达能力随原子事实数量呈指数增长。

1.2 使用 $(X)^*$ 表示 $X$ 的任意有限个副本，我们可以将该模式描述为：“句子可以（不断）继续下去。”

1.3 从示例中确实可以得出存在无限多个句子的结论。不过，每个句子的长度都是有限的。无限事物的有限集合与有限事物的无限集合不同。英语句子集就是无限有限事物集合的一个例子。因此，“句子可以不断继续”并不意味着单个句子可以无限延长，而是指构建越来越长句子的过程可以无限继续。

## 第2章练习题解答

2.1 由于 $\emptyset$ 没有成员，因此显然 $\emptyset$ 的每个成员都是 $A$ 的成员，即 $\emptyset \subseteq A$。

2.2 空集 $\emptyset$ 没有成员，而 $\{\emptyset\}$ 恰好有一个成员，即 $\emptyset$。

2.3

$\overline{\overline{A}} = U - \overline{A} = U - (U - A) = \{x \in U \mid x \notin (U - A)\} = \{x \in U \mid x \in A\} = A.$

2.4

$\{(\text{Ks, Ks}), (\text{Ks, Kr}), (\text{Ks, A}), (\text{Kr, Ks}), (\text{Kr, Kr}), (\text{Kr, A}), (\text{A, Ks}), (\text{A, Kr}), (\text{A, A})\}$.

2.5 $\{(n, n + 4) \mid n \in \mathbb{N}\}$.

2.6 已知 $R' \subseteq R$，我们只需证明 $R = R'$ 的另一半，即证明 $R \subseteq R'$。为此，假设 $(x, y) \in R$。则 $(y, x) \in R'$。根据 $R' \subseteq R$，可得 $(y, x) \in R$。但这意味着 $(x, y) \in R'$。由于我们已证明任意对 $(x, y)$ 若在 $R$ 中则也在 $R'$ 中，因此已证明 $R \subseteq R'$。

2.7

- (1) 非传递，因为关系包含 (1, 2) 和 (2, 3) 但不包含 (1, 3)
- (2) 非传递，因为关系包含 (1, 3) 和 (3, 4) 但不包含 (1, 4)
- (3) 传递
- (4) 非传递，因为关系包含 (1, 2) 和 (2, 1) 但不包含 (1, 1)
- (5) 传递

2.8 这源于以下事实：条件“对所有 x, y, z，若 $(x, y) \in R$ 且 $(y, z) \in R$，则 $(x, z) \in R$”等价于：“对所有 x, z，若存在 y 使得 $(x, y) \in R$ 且 $(y, z) \in R$，则 $(x, z) \in R$”。

2.9 一个例子是自然数上的“小于”关系。它是传递的，但如果将其与自身复合，我们得到关系 \(\{(n, n + 2) \mid n \in \mathbb{N}\}\)（“至少小于两个”），这与“小于”不同。

2.10 若 $s$ 由 $n \mapsto n + 1$ 给出，则 $s \cdot s$ 由 $n \mapsto n + 2$ 给出。

2.11 与自然数上的关系 $\le$ 对应的特征函数是函数 $f: (\mathbb{N}, \mathbb{N}) \to \{\text{True, False}\}$，其中 $f(n, m)$ 当且仅当 $n \le m$ 时等于 True。

2.12 设 $f: A \to B$ 为一个函数。我们需要证明关系 $R \subseteq A^2$（定义为 $(x, y) \in R$ 当且仅当 $f(x) = f(y)$）是一个等价关系。该关系是自反的，因为对所有 $x \in A$ 都有 $f(x) = f(x)$，因此对所有 $x \in A$ 都有 $(x, x) \in R$。假设 $(x, y) \in R$。这意味着 $f(x) = f(y)$。那么也有 $f(y) = f(x)$，即 $(y, x) \in R$。所以 $R$ 是对称的。最后，假设 $(x, y) \in R$ 且 $(y, z) \in R$。则 $f(x) = f(y)$ 且 $f(y) = f(z)$。由此可得 $f(x) = f(z)$，即 $(x, z) \in R$，我们已证明 $R$ 是传递的。

2.13

\((\lambda f \lambda x \to f (f x)) (\lambda y \to 1 + y)\)
\(\xrightarrow{\beta} \lambda x \to (\lambda y \to 1 + y) ((\lambda y \to 1 + y) x)\)
\(\xrightarrow{\beta} \lambda x \to (\lambda y \to 1 + y) (1 + x)\)
\(\xrightarrow{\beta} \lambda x \to 1 + (1 + x)\)

2.14

\((\lambda x \to x x) (\lambda x \to x x)\)
\(\xrightarrow{\beta} (\lambda x \to x x) (\lambda x \to x x)\)
\(\xrightarrow{\beta} \dots\)

\((\lambda x \to x x x) (\lambda x \to x x x)\)
\(\xrightarrow{\beta} (\lambda x \to x x x) (\lambda x \to x x x) (\lambda x \to x x x)\)
\(\xrightarrow{\beta} \dots\)

2.15

| 表达式 | 类型 |
| --- | --- |
| Dorothy likes Toto | t |
| Dorothy | e |
| \(\lambda y \to y \text{ likes Toto}\) | e \to t |
| \(\lambda x \lambda y \to y \text{ likes } x\) | e \to e \to t |
| Toto | e |

2.16 不可能为 \((\lambda x \to x x) (\lambda x \to x x)\) 找到一个有限类型。若要使其具有类型 $\tau$，则必须满足 $(\lambda x \to x x) : \delta \to \tau$ 且 $(\lambda x \to x x) : \tau$（根据应用的类型规则）。因此我们可以得出 $\tau$ 等于 $\delta \to \tau$，这是不可能的，因为类型系统不是递归的。（你可以思考 $\lambda x \to x x$ 中 $x$ 的类型来做同样的考虑）

2.17 *非常* 的适当类型是 \((\text{N} \to \text{N}) \to (\text{N} \to \text{N})\)。那么：

- ((very_(N->N)->(N->N) friendly_(N->N)) wizards)_N
- (((very_(N->N)->(N->N)) (very_(N->N)->(N->N)) friendly_(N->N))) wizards)_N

注意，类型 N -> N 也适用于该示例，括号如下：

(very (friendly wizard))。

但这会做出错误的预测，即 (very_N->N wizards_N) 也是类型正确的。

## 第3章练习题解答

```
module SolFPH where

import FPH
```

3.1 运算符 `^` 的优先级高于 `*` 和 `/`，而 `*` 和 `/` 的优先级又高于 `+` 和 `-`。

3.2 解释器将其读作 `2 ^ (3 ^ 4)`，因为我们得到：

```
Prelude> 2^3^4
2417851639229258349412352
Prelude> 2^(3^4)
2417851639229258349412352
Prelude> (2^3)^4
4096
```

3.3 `(:)` 的一般类型是 `a -> [a] -> [a]`。在这个特定示例中，它用于在字符串前放置一个字符，因此类型实例化为

Char -> [Char] -> [Char]。

3.4 `(>3)` 表示大于 3 的属性，即 `\lambda x -> x > 3`，而 `(3>)` 表示小于 3 的属性，即 `\lambda x -> 3 > x`。

3.5 `putStrLn (story (-1))` 会无限循环，因为每一步控制变量 k 都会减 1，因此基准情况 0 永远不会达到。

3.6 递归定义需要一个基准情况，而 GNU 定义为 'GNU's not Unix' 没有基准情况。（这种没有基准情况的递归定义称为共递归。）

3.7 你可能期望 `(\ x y -> x /= y)` 的类型为 `a -> a -> Bool`，但实际上你得到的是 `(Eq a) => a -> a -> Bool`。这是因为不等式的这种通用类型只能由其实例可检查相等性的类型来实例化。

3.8 没有区别。（表达式 f 和 \x -> f x 之间的等价称为 η-等价，从 \x -> f x 到 f 的归约步骤称为 η-转换。）

3.9 函数组合 `all . (/=)` 的类型是

(Eq a) => a -> [a] -> Bool。

该函数检查类型 a 的一个项是否不等于类型 [a] 列表中的所有元素。因此，一个合适的名称是 notElem，意为“不属于元素”。

3.10 `all . (==)` 的类型与 `all . (/=)` 相同：

(Eq a) => a -> [a] -> Bool。

这个函数组合的合适名称是 elem，意为“属于元素”：

3.11 测试无限列表相等性的算法可以如下进行。测试两个列表的首元素是否相等。如果不相等，返回 False，否则继续处理列表的其余部分，直到找到两个不相等的元素。请注意，这种方式下无限列表的相等性只能在有限步数内被证伪，而不能被验证。以下是一个实现（适用于有限列表和无限列表）：



```haskell
listEq :: (Eq a) => [a] -> [a] -> Bool
listEq []     []     = True
listEq []     _      = False
listEq _      []     = False
listEq (x:xs) (y:ys) = x == y && listEq xs ys
```

如果输入列表保证是无限的，可以删除前三个子句：

```haskell
infListEq :: (Eq a) => [a] -> [a] -> Bool
infListEq (x:xs) (y:ys) = x == y && infListEq xs ys
```

对 `infListEq xs ys` 的调用，其中 `xs` 和 `ys` 都是无限的，将产生 `False` 或永远运行。

### 3.12

```haskell
minList :: Ord a => [a] -> a
minList [x]     = x
minList (x:y:ys) = minList ((min x y) : ys)
```

请注意，此函数在 Haskell Prelude 中预定义为 `minimum`。

### 3.13

```haskell
delete :: Ord a => a -> [a] -> [a]
delete x []     = []
delete x (y:ys) | x == y    = ys
              | otherwise = y : (delete x ys)
```

为了删除 x 的每个出现，函数在 `x == y` 的情况下也必须是递归的，即必须返回 `delete x ys` 而不是 `ys`。

### 3.14

```haskell
str :: Ord a => [a] -> [a]
str [] = []
str xs = x : str (delete x xs)
    where x = minList xs
```

### 3.16

```haskell
averageLength :: String -> Rational
averageLength sonnet = average (map f (words sonnet))
    where f = length . filter (`notElem` "?;,.")
```

### 3.17

```haskell
sublist :: Ord a => [a] -> [a] -> Bool
sublist [] [] = True
sublist xs [] = False
sublist xs (y:ys) = prefix xs (y:ys) || sublist xs ys
```

### 3.18 vh 的类型是 Char -> Char。

### 3.19

```haskell
data DeclClass = One | Two | Three | Four | Five

swedishPlural :: String -> DeclClass -> String
swedishPlural noun = case noun of
    One -> init noun ++ "or"
    Two -> init noun ++ "ar"
    Three -> if (last noun) `elem` swedishVowels
        then noun ++ "r"
        else noun ++ "er"
    Four -> noun ++ "n"
    Five -> noun
```

```haskell
appendSuffixX :: [Phoneme] -> [Phoneme] -> [Phoneme]
appendSuffixX stem suffix = stem ++ map (vh (vow stem)) suffix
    where
    vow = head . filter (`elem` yaelmaniVowels)
    hi = fValue High
    vh p p' | hi p == hi p' = (fMatch Back (fValue Back p)
        . fMatch Round (fValue Round p)) p'
    | otherwise = p'
```

## 第4章练习题解答

```haskell
module SolFSynF where

import Data.List
import FSynF
```

### 4.1

- 列 -> A | B | C | D | E | F | G | H | I | J
- 行 -> I | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10
- 攻击 -> 列 行
- 舰船 -> 战列舰 | 护卫舰 | 潜艇 | 驱逐舰
- 反应 -> 未命中 | 命中舰船 | 击沉舰船
- 回合 -> 攻击 反应
- 投降 -> 攻击 被击败
- 游戏 -> 投降 | 回合 游戏

- 颜色 → 红色 | 黄色 | 蓝色 | 绿色 | 橙色
- 答案 → 黑色 | 白色
- 猜测 -> 颜色 颜色 颜色 颜色
- 反应 → {答案}
- 回合 -> 猜测 反应
- 游戏 -> 回合 | 回合 回合 | 回合 回合 回合 | 回合 回合 回合 回合 回合

### 4.3 国际象棋语法：

```text
figure → King | Queen | Knight | Rook | Bishop | Pawn
row → a | b | c | d | e | f | g | h
column → 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8
whitemove → figure row column
blackmove → figure row column
game → whitemove blackmove game
```

宾果游戏的语法留给读者。

### 4.4 无上下文无穷语言的确定迹象是形式为 A → WAV 的产生式，其中 W 和 V 不能同时为空。一个例子是产生式规则 game → turn game。这称为非终结符的递归使用。递归也可以是间接的，通过一个或多个其他非终结符：A → WBV, B → YAZ 是 A, B 递归使用的示例。检查语法中这种递归，你就能发现那些生成无穷语言的语法。

### 4.5 为空字符串引入重写符号 eps：

```text
character → A | ... | Z | a | ... | z | - | . | , | ! | ? | ; | :
string → eps | character string
eps →
```

### 4.6 我们为形容词 (ADJ) 添加一条规则，并扩展 CN 的规则，使其可以在普通名词前加上形容词（请注意，这是递归的，并允许像 *快乐邪恶的侏儒* 这样的名词短语）。

```text
ADJ → happy | evil
CN → ... | ADJ CN
```

### 4.7 首先，我们添加两条规则，用于从介词和名词短语构建介词短语。然后，我们扩展名词短语的规则，以生成像 *拿着剑的巨人* 这样的名词短语。请注意，我们并不简单地添加递归产生式 NP → NP PP。如果我们这样做，我们将只允许任意多个介词短语作为名词短语的修饰语，但也会生成像 *小木头人拿着剑* 这样的名词短语（我们希望排除）。最后，我们还扩展动词短语规则，用于用介词短语构建动词短语。

```text
P → with
PP → P NP
NP → ... | DET CN PP
VP → ... | TV NP PP
```

### 4.8 我们用以下产生式扩展片段：

```text
COORD → and
RCN → ... | CN that VP COORD VP
      | CN that NP TV COORD NP TV
```

这些规则考虑到只有“平行”的 RCN 才能协调（参见 [Ros67]）；而 *帮助了金发姑娘并欣赏白雪公主的侏儒* 是可以接受的，但像 *被金发姑娘帮助并欣赏白雪公主的侏儒* 这样的名词短语是不合语法的。

然而，它们的缺点是不递归，因此除非添加更多产生式，否则我们无法生成 *帮助了金发姑娘并欣赏那个颤抖的公主的侏儒* 并大笑。当然，我们可以这样做，但我们似乎错过了一个概括。

### 4.12 假设 p 表示巫师擦拭他的魔杖，q 表示巫师学习新法术，r 表示巫师很懒，s 表示农民将与魔鬼交易，t 表示农民有计划智胜魔鬼，u 表示独角兽存在，v 表示龙存在，w 表示地精存在。那么我们可以按如下方式翻译句子。

- 1. 巫师擦拭他的魔杖并学习新法术，或者他很懒。(4.1) ~ ((p ∧ q) ∨ r)
- 2. 农民只有在有计划智胜魔鬼时才会与魔鬼交易。(4.2) ~ ~(s ∧ ~t)
- 3. 如果独角兽和龙都不存在，那么地精也不存在。(4.3) ~ ~(~u ∧ ~v ∧ w)

问题是为“仅当”和“如果...那么”找到合理的翻译。

### 4.13 定义 F1 (+) F2 为 (F1 ∧ ~F2) ∨ (~F1 ∧ F2)。

### 4.14 波兰表示法的命题逻辑公式具有唯一可读性。原子命题肯定具有唯一可读性。假设 P 具有唯一可读性。那么 ~P 也具有。假设 P1 和 P2 具有唯一可读性。那么 ^P1P2 和 V P1P2 也具有唯一可读性。

### 4.15

```haskell
opsNr :: Form -> Int
opsNr (P _) = 0
opsNr (Ng f) = 1 + opsNr f
opsNr (Cnj fs) = 1 + sum (map opsNr fs)
opsNr (Dsj fs) = 1 + sum (map opsNr fs)
```

### 4.16

```haskell
depth :: Form -> Int
depth (P _ _) = 0
depth (Ng f) = 1 + depth f
depth (Cnj []) = 1
depth (Cnj fs) = 1 + maximum (map depth fs)
depth (Dsj []) = 1
depth (Dsj fs) = 1 + maximum (map depth fs)
```

### 4.17

```haskell
propNames :: Form -> [String]
propNames (P name) = [name]
propNames (Ng f) = propNames f
propNames (Cnj fs) = (sort.nub.concat) (map propNames fs)
propNames (Dsj fs) = (sort.nub.concat) (map propNames fs)
```

### 4.18

## 第5章练习题解答

```haskell
module SolFSemF where

import FSynF
import FSemF
import InfEngine
import System.Random
```

注意：System.Random 用于 Mastermind 实现中的随机数生成。

### 5.1 如第 ?? 页图片所示，战列舰占据五个方格，护卫舰四个，驱逐舰三个，潜艇两个。要检查一艘舰船是否被攻击击沉，请找出该船 ocu

```haskell
sunk :: Attack -> Ship -> State -> Bool
sunk (row,column) (positions,earlierHits) Battleship
sunk (row,column) Frigate
sunk (row,column) Submarine
sunk (row,column) Destroyer
```

### 5.2 还有很多其他话要说。例如，当攻击不属实时，你不应大喊“命中”（质量准则）。你不应对攻击保持沉默（数量准则）。你不应咕哝些听不懂的话作为对攻击的回应（表达方式准则）。在表述攻击时，你应该大声清晰地说话（表达方式准则）。简而言之，格赖斯准则告诉你要按照规则玩游戏，也告诉你如何解释规则的一两件事。

### 5.3

- (1) V+(¬p ∨ p) = 1，
- (2) V+(p ∧ ¬p) = 0，
- (3) V+(¬(p ∨ ¬p)) = 0
- (4) V+(¬(p ∧ ¬p)) = 1，
- (5) V+(p ∨ (q ∧ r)) = 1。

### 5.4 重言式是对于任何赋值都为真的公式。如果你否定一个重言式，你会得到一个对于任何赋值都为假的公式。按定义，这是矛盾式。反之亦然，因此任何被否定的矛盾式都是重言式。

### 5.5

- (1) p ∧ ¬q 被 p ↦ 1, q ↦ 0 满足。
- (2) p ∧ ¬p 不可满足。
- (3) p → ¬p 被 p ↦ 0 满足。

### 5.6





- (1) ¬¬p ≡ p 为真。
- (2) p → q ≡ ¬p ∨ q 为真。
- (3) ¬(p ↔ q) ≡ ¬p ∧ q 为假。

### 5.7

- (1) p ⊨ p ∨ q 为真。
- (2) p → q ⊨ ¬p → ¬q 为假。
- (3) ¬q ⊨ p → q 为假。
- (4) ¬p, q → p ⊨ ¬q 为真。

### 5.8

假设 F1 ⊨ F2。这意味着每个使 F1 为真的赋值也使 F2 为真。这反过来意味着每个使 F2 为假的赋值也使 F1 为假。但这意味着每个使 ¬F2 为真的赋值也使 ¬F1 为真。换句话说，¬F2 ⊨ ¬F1。

### 5.10

```
impliesL :: [Form] -> Form -> Bool
impliesL = implies . Cnj
```

### 5.11

```
propEquiv :: Form -> Form -> Bool
propEquiv f1 f2 = implies f1 f2 && implies f2 f1
```

### 5.12

```
altEval :: [String] -> Form -> Bool
altEval [] (P c) = False
altEval (i:xs) (P c)
| c == i = True
| otherwise = altEval xs (P c)
altEval xs (Ng f) = not (altEval xs f)
altEval xs (Cnj fs) = all (altEval xs) fs
altEval xs (Dj fs) = any (altEval xs) fs
```

### 5.13

如果允许颜色重复，则有 5⁴ 种可能的设置：第一个位置有五种颜色选择，乘以第二个位置有五种颜色选择，乘以第三个位置有五种颜色选择，乘以第四个位置有五种颜色选择。如果禁止颜色重复，则还剩下 5 × 4 × 3 × 2 种设置。第一个位置有五种选择，第二个位置少一种选择，因为第一个位置的颜色在第二个位置被排除，以此类推。

### 5.14

第一个位置的公式：

```
r1 <-> ~(r1 \/ b1 \/ g1 \/ o1)
/\ g1 <-> ~(r1 \/ b1 \/ g1 \/ o1)
/\ b1 <-> ~(r1 \/ g1 \/ b1 \/ o1)
/\ g1 <-> ~(r1 \/ y1 \/ b1 \/ o1)
/\ o1 <-> ~(r1 \/ y1 \/ b1 \/ g1).
```

我们要找的公式是四个位置公式的合取。

### 5.15

首先包含给定的函数：

```
getColours :: IO [Colour]
getColours = do
 i <- getStdRandom (randomR (0,4))
 j <- getStdRandom (randomR (0,4))
 k <- getStdRandom (randomR (0,4))
 l <- getStdRandom (randomR (0,4))
 return [toEnum i,toEnum j, toEnum k, toEnum l]
```

接下来，为给定的秘密定义一个游戏：

```
playgame :: [Colour] -> IO ()
playgame secret =
  do
    putStrLn "Give a sequence of four colours from RGBYO"
    str <- getLine
    let guess = string2pattern str
    in if guess /= secret
       then let answer = reaction secret guess
            in do
                 putStrLn (show answer)
                 putStrLn "Please make another guess"
                 playgame secret
       else putStrLn "correct"
```

最后，生成秘密并为该秘密运行游戏的函数。

```
mm :: IO ()
mm = do
  secret <- getColours
  playgame secret
```

### 5.16

愚蠢的猜测是之前反馈已经排除的猜测。要检查这一点，我们必须跟踪信息状态。stupid 函数根据当前状态检查猜测，如下所示。

```
stupid :: [Pattern] -> Pattern -> Bool
stupid state guess = notElem guess state
```

初始信息状态由以下给出：

```
startState :: [Pattern]
startState = let colours = [minBound..maxBound] in
             [ [c1,c2,c3,c4] | c1 <- colours, c2 <- colours,
                               c3 <- colours, c4 <- colours ]
```

使用此功能的 Mastermind 游戏新版本：

```
play :: IO()
play = play0 startState
```

```
play0 :: [Pattern] -> IO()
play0 state =
  do
    putStrLn "Give a sequence of four colours from RGBYO"
    str <- getLine
    let guess = string2pattern str
    in do
      if stupid state guess
      then putStrLn "Not very clever"
      else putStrLn "Hmm, clever guess.."
      if guess /= secret
      then let answer = reaction secret guess
      in do
        putStrLn (show answer)
        putStrLn "Please make another guess"
        play0 (updateMM state guess answer)
      else putStrLn "correct"
```

### 5.17

- (1) 要看出 ∀x(Ax ∧ Bx) 比“所有A都是B”更强，请考虑 A = {a}, B = {a, b} 的模型。在这个模型中，“所有A都是B”为真，但 ∀x(Ax ∧ Bx) 为假，因为 b 是一个反例：话语域中一个是 B 但不是 A 的元素。

- (2) 要看出 ∃x(Ax → Bx) 比“有些A是B”更弱，请考虑 \( A = \emptyset \) 和 \( B = \{b\} \) 的模型。那么 \( b \) 具有属性 \( \lambda x.Ax \to Bx \)，所以 \( \exists x(Ax \to Bx) \) 为真。但在这个模型中，“有些A是B”为假。

### 5.18

- 有人在走路，有人在说话。(5.4)
- \(\exists x(Person \ x \land Walk \ x \land Talk \ x)\)
- 没有巫师施法或调制药水。(5.5)
- \(\neg \exists x(Wizard \ x \land \exists y \exists z((Spell \ y \land Cast \ x \ z) \lor (Potion \ z \land Mix \ x \ z)))\)
- 每首由公主演唱的民谣都是美丽的。(5.6)
- \(\forall x \forall y((Ballad \ x \land Princess \ y \land Sing \ y \ x) \to Beautiful \ x)\)
- 如果一名骑士发现一条龙，他就会与它战斗。(5.7)
- \(\forall x \forall y((Knight \ x \land Dragon \ y \land Find \ x \ y) \to Fight \ x \ y)\)

### 5.19

- (1) \( M \models \exists x(Px \land Rxx) \) 为真。
- (2) \( M \models \forall x(Px \to \exists y Rxy) \) 为真。
- (3) \( M \models \forall x(\exists y Rxy \to Rxx) \) 为假。

### 5.20

- (1) \(\models \forall x Px \lor \exists x \neg Px \) 为真。
- (2) \(\models \exists x \exists y Rxy \to \exists x \exists y Ryx \) 为假。
- (3) \(\models \forall x Rxx \to \forall x \exists y Rxy \) 为真。
- (4) \(\models \exists x Rxx \to \forall x \exists y Ryx \) 为假。

### 5.21

定义 \( F_a^v \) 如下。

- \( (P(t))_d^v := P(t_a^v) \)
- \( (R(t_1, t_2))_d^v := R(t_{1a}^v, t_{2a}^v) \)
- \( (S(t_1, t_2, t_3))_d^v := S(t_{1a}^v, t_{2a}^v, t_{3a}^v) \)
- \( (\neg F)_d^v := \neg F_d^v \)
- \( (F_1 \land F_2)_d^v := F_{1d}^v \land F_{2d}^v \)
- \( (F_1 \lor F_2)_d^v := F_{1d}^v \lor F_{2d}^v \)
- \( (\forall v F)_d^v := \forall v F \)
- \( (\forall u F)_d^v := \forall u F_d^v \text{ for } u \text{ different from } v \)
- \( (\exists v F)_d^v := \exists v F_d^v \)
- \( (\exists u F)_d^v := \exists u F_d^v \text{ for } u \text{ different from } v \)

### 5.22

假设模型 M 有一个域 D，D 中的每个 \( d \in D \) 都有一个名称 \(\hat{d}\)。在真值定义的新版本中使用 \( F_d^v \)，其中语言的所有闭合公式都定义了真值。请注意，不需要变量赋值。还请注意，\( a, a_1, \dots \) 用于语言的常量；这包括形式为 \(\hat{d}\) 的新名称。

- \( M \models P(a) \text{ iff } I(a) \in I(P) \)
- \( M \models R(a_1, a_2) \text{ iff } (I(a_1), I(a_2)) \in I(R) \)
- \( M \models S(a_1, a_2, a_3) \text{ iff } (I(a_1), I(a_2), I(a_3)) \in I(S) \)
- \( M \models a_1 = a_2 \text{ iff } I(a_1) = I(a_2) \)
- \( M \models \neg F \text{ iff it is not the case that } M \models F \)
- \( M \models (F_1 \land F_2) \text{ iff } M \models F_1 \text{ and } M \models F_2 \)
- \( M \models (F_1 \lor F_2) \text{ iff } M \models F_1 \text{ or } M \models F_2 \)
- \( M \models \forall v F \text{ iff for all } d \in D \text{ it holds that } M \models F_d^v \)
- \( M \models \exists v F \text{ iff for at least one } d \in D \text{ it holds that } M \models F_d^v \)

### 5.23

### 5.24

- (1) \(\forall x P x \equiv \exists x P x\) 不成立。在空域模型上，\(\forall x P x\) 为真，但 \(\exists x P x\) 为假。如果要求所有模型都有非空的话语域，则该语句成立。

- (2) \(\exists x \exists y Rxy \equiv \exists x Rxx\) 不成立。考虑域为 \(\{a, b\}\) 的模型，其中 \(R\) 被解释为 \(\{(a, b)\}\)。那么 \(\exists x \exists y Rxy\) 为真，但 \(\exists x Rxx\) 为假。

- (3) \(\exists y \forall x Rxy \equiv \forall x \exists y Rxy\) 成立。如果存在某样东西是每个女人都渴望的，那么对于每个女人来说，都有她渴望的东西。

### 5.25

- (1) \(\forall x \forall y (Rxy \rightarrow Ryx), Rab \vDash Rba\) 成立。第一个前提陈述 \(R\) 是对称的。所以如果 \(Rab\) 为真，\(Rba\) 也必须为真。

- (2) \(\forall x \forall y (Rxy \rightarrow Ryx), Rab \vDash Raa\) 不成立。第一个前提陈述 \(R\) 是对称的。但对称性不蕴含自反性。考虑域为 \(\{a, b\}\) 且 \(R\) 被解释为 \(\{(a, b), (b, a)\}\) 的模型。那么在这个模型中两个前提都为真，但结论为假。

### 5.26

我们已经看到，全称陈述使用蕴含进行翻译。该公式表明，对于话语域中的一切，如果它是男孩，那么存在他所爱的女孩。如果我们不考虑时态，这正确地表达了 *每个男孩都爱了一个女孩* 的含义。

### 5.27

- 每个笑的女孩都帮助了一个男孩。\(\forall x ((Girl \land Laugh x) \rightarrow \exists y (Boy y \land Help x y))\) (5.8)

- 没有战栗的巨人杀死每个矮人。\(\neg \exists x ((Giant x \land Shudder x) \land \forall y (Dwarf y \rightarrow Kill x y))\) (5.9)

- 每个公主都爱了每个杀死巨人的矮人。\(\forall x \forall y ((Princess x \land Dwarf y \land \exists z (Giant z \land Kill y z)) \rightarrow Love x y)\) (5.10)

- 每个男孩都钦佩了一个没有巫师帮助的女孩。\(\forall x (Boy x \rightarrow \exists y (Girl y \land \neg \exists z (Wizard z \land Help z y) \land Admire x y))\) (5.11)




注意：还有其他解决方案，但它们与这里给出的公式在逻辑上是等价的。这是因为相同的内容可以用不同的公式在谓词逻辑中表达。

### 5.28

### 5.29

### 5.30

### 5.31

### 5.32 事实中对类的提及：

```
mention :: Class -> (Class, Class, Bool) -> Bool
mention xs (ys, zs, _) =
    elem xs [ys,zs] || elem (opp xs) [ys,zs]
```

```
filterKB :: Class -> KB -> KB
filterKB xs = filter (mention xs)
```

```
report :: KB -> Class -> [Statement]
report kb as = map f2s (filterKB as kb)
```

```
module SolMCWPL where
import Model
import MCWPL
```

### 6.2

表达式 (passivize admire) G 检查对 (Unspec,G) 是否在 admire 的外延中，而实际上不在。然而，我们希望推断：如果 (x,G) 与某个实体 x 在关系中，那么 (Unspec,G) 也在该关系中。到目前为止，我们的实现不知道如何进行此推断，因此需要告诉它。实现这一点的一种方法是构建关系在从某个实体 x 移动到 Unspec 下的闭包：

```
unspecClose :: [(Entity,Entity)] -> [(Entity,Entity)]
unspecClose r = r ++ [ (Unspec,y) | x <- entities,
 y <- entities,
 (x,y) `elem` r ]
++ [ (x,Unspec) | x <- entities,
 y <- entities,
 (x,y) `elem` r ]
```

然后我们可以像下面这样定义类似 admire 的关系：

```
admire = curry (`elem` (unspecClose [(x,G) | x <- entities, person x]))
```

### 6.3

```
passivize :: ThreePlacePred -> TwoPlacePred
passivize r = \ x y -> r Unspec x y
```

- 6.5
- 6.6
- 6.7

```
checkSentence :: S -> Bool
checkSentence s = eval entities intPreds ...

intPreds :: String -> [Entity] -> Bool
intPreds "girl" = girl
```

## 第 7 章练习参考答案

```
module SolTCOM where

import TCOM
```

- 7.1

```
tree :: Integer -> [(Integer,Integer)]
tree n = [(n,x) | x <- [0..n]]

treeOfNumbers :: [(Integer,Integer)]
treeOfNumbers = concat [ tree n | n <- [0..] ]
```

- 7.2
- 7.3

```
type Quant = (Integer -> Bool) -> [Integer] -> Bool

check :: Quant -> (Integer,Integer) -> Bool
check q (n,m) = q (\ x -> 0 < x && x <= m) [1..n+m]

genTree :: Quant -> [(Integer,Integer)]
genTree q = filter (check q) treeOfNumbers
```

以下是两个示例应用，使用 Haskell 中预定义的量词：

```
SolTCOM> take 10 (genTree all)
[(0,0),(0,1),(0,2),(0,3),(0,4),(0,5),(0,6),(0,7),(0,8),(0,9)]
SolTCOM> take 10 (genTree any)
[(0,1),(1,1),(0,2),(2,1),(1,2),(0,3),(3,1),(2,2),(1,3),(0,4)]
```

- 7.4
- 7.5
- 7.6
- 7.7
- 7.8
- 7.9
- 7.10
- 7.11
- 7.12
- 7.13
- 7.14
- 7.15
- 7.16
- 7.17
- 7.18
- 7.19
- 7.20
- 7.21
- 7.22
- 7.23
- 7.24
- 7.25

## 第 8 章练习参考答案

```
module SolEAI where
import FSynF
import Model
import Model12
import TCOM
import EAI
```

### 8.1

一头牛仍然会有四条腿。在假设情境中，人们会说“五”，但这对我们无关紧要。我们知道如何称呼一条尾巴。

### 8.7

```
cnINT :: CN -> World -> Entity -> Bool
cnINT Girl = iGirl
cnINT Princess = iPrincess
intensCN :: CN -> IEntity -> IBool
intensCN = iProp . cnINT
```

### 8.8

```
npINT :: NP -> World -> (Entity -> Bool) -> Bool
npINT np = \ i -> intNP np
intensNP :: NP -> (IEntity -> IBool) -> IBool
intensNP = iPropToB . npINT
```

## 第 9 章练习参考答案

```
module SolP where

import P
```

### 9.1

```
immdominance :: ParseTree a b -> Rel Pos
immdominance t = [ (p,q) | (p,q) <- properdominance t,
                     not (any (inbetween p q) (pos t)) ]
  where inbetween p q r = (p,r) `elem` (properdominance t)
      && (r,q) `elem` (properdominance t)
```

### 9.2

对于 (1)，假设 $p$ 支配 $q$。那么显然，$p$ 的任何姐妹节点都不支配 $q$。由此可知，$p$ 不 c-command $q$。因此，(1) 由 $p$ c-command $q$ 通过对位命题得出。

对于 (2)，我们再次通过对位命题进行推理。假设 $q$ 支配 $p$。那么不存在支配 $q$ 的 $p$ 的姐妹节点。因此，$p$ 不 c-command $q$。

(3) 采用同样的方法。假设支配 $p$ 的最低分支节点不支配 $q$。那么不存在支配 $q$ 的 $p$ 的姐妹节点。因此，$p$ 不 c-command $q$。

### 9.3

```
mutualcCommand :: ParseTree a b -> Rel Pos
mutualcCommand t = [ (p,q) | (p,q) <- cCommand t,
(q,p) `elem` cCommand t ]
```

以下是互为 c-command 与姐妹节点关系重合的原因：

假设 $p$ 和 $q$ 互为 c-command。由于 $p$ c-commands $q$，$p$ 有一个支配 $q$ 的姐妹节点 $r$。而且，$r$ 和 $q$ 必须是同一节点：如果 $r$ 真支配 $q$，那么 $q$ 就不可能有一个支配 $p$ 的姐妹节点，这与 $q$ 确实有这样的姐妹节点（因为它 c-commands $p$）的事实相矛盾。因此 $r = q$，由于 $p$ 和 $r$ 是姐妹节点，$p$ 和 $q$ 也是姐妹节点。

另一个方向更加直接：如果 $p$ 和 $q$ 是姐妹节点，那么显然存在一个既是 $p$ 的姐妹节点又支配 $q$ 的位置（即 $q$ 本身），以及一个既是 $q$ 的姐妹节点又支配 $p$ 的位置（即 $p$ 本身）。因此，$p$ 和 $q$ 互为 c-command。

### 9.4

在树中，位置 $p$ *紧接在前于* 位置 $q$ 是指 $p$ 在 $q$ 之前，且不存在位置 $r$ 使得 $p$ 在 $r$ 之前且 $r$ 在 $q$ 之前。

```
impprecedence :: ParseTree a b -> Rel Pos
impprecedence t = [ (p,q) | (p,q) <- precedence t,
          not (any (inbetween p q) (pos t)) ]
  where inbetween p q r = (p,r) `elem` (precedence t)
          && (r,q) `elem` (precedence t)
```

### 9.5

```
command :: ParseTree a b -> Rel Pos
command t = [ (p,q) | p <- pos t,
          q <- pos t,
          (p,q) `notElem` (dominance t),
          (q,p) `notElem` (dominance t),
          ([],p) `elem` (dominance t),
          ([],q) `elem` (dominance t) ]
```

- 9.6
- 9.7
- 9.8
- 9.9
- 9.10
- 9.11
- 9.12
- 9.13
- 9.14
- 9.15
- 9.16

## 第 10 章练习参考答案

```
module Sol1HRAS where
import HRAS
```

- 10.1
- 10.2
- 10.3
- 10.4
- 10.5

## 第 11 章练习参考答案

```
module Sol1CPSS where
import CPSS
```

### 11.1

两者的类型均为 ((e -> t) -> t) -> t。

```
[[__ helped Dorothy]] = λQ ⇒ (Q (Help d))
[[Alice helped__]] = λQ ⇒ (Q (λx ⇒ ((Help x) a)))
```

形容词的类型如下：

| 值类型 | 继续类型 | 计算类型 |
|---|---|---|
| (e → t) → (e → t) | ((e → t) → (e → t)) → t | ((e → t) → (e → t)) → t → t |

### 11.3

为了计算 Everyone admired Goldilocks 的含义，先计算动词短语 admired Goldilocks 的含义。这与第 299 页 helped Dorothy 的含义计算平行，因此我们只给出结果：

```
[[admired Goldilocks]] = λk ↦ (k (Admire g))
```

接下来，将这个动词短语含义应用于 everyone 的含义：

```
[[admired Goldilocks]] [everyone]
= λk ↦ ([everyone] (λn ↦ ([[admired Goldilocks]] (λm ↦ (k (m n))))))
= λk ↦ ([everyone] (λn ↦ ((λk' ↦ (k' (Admire g))) (λm ↦ (k (m n))))))
β→ λk ↦ ([everyone] (λn ↦ (k ((Admire g) n))))
= λk ↦ ((λk' ↦ ∀x((Person x) → (k' x))) (λn ↦ (k ((Admire g) n))))
β→ λk ↦ ∀x((Person x) → (k ((Admire g) x)))
```

为了计算 Goldilocks admired someone 的含义，同样先从计算动词短语含义开始：

```
[[admired]] [[someone]]
= λk ↦ ([someone] (λn ↦ ([[admired]] (λm ↦ (k (m n))))))
= λk ↦ ([someone] (λn ↦ ((λk' ↦ (k' Admire)) (λm ↦ (k (m n))))))
β→ λk ↦ ([someone] (λn ↦ (k (Admire n))))
= λk ↦ ((λk' ↦ ∃x((Person x) ∧ (k' x))) (λn ↦ (k (Admire n))))
β→ λk ↦ ∃x((Person x) ∧ (k (Admire x)))
```

接下来，将这个动词短语含义应用于 Goldilocks 的含义（我们用 (P x) 作为 (Person x) 的缩写，用 (A x) 作为 (Admire x) 的缩写）：

```
[[[admired someone] [Goldilocks]]]
= λk -> [[[Goldilocks]] (λn -> [[[admired someone] (λm -> (k (m n)))))]
= λk -> [[[G]] (λn -> (λk' -> ∃x((P x) ∧ (k' (A x))) (λm -> (k (m n)))))]
→ᵦ λk -> [[[G]] (λn -> ∃x((P x) ∧ (k ((A x) n))))]
= λk -> ((λk' -> (k' g)) (λn -> ∃x((P x) ∧ (k ((A x) n)))))
→ᵦ λk -> ∃x((P x) ∧ (k ((A x) g)))
```

### 11.6

我们再次使用 (P x) 作为 (Person x) 的缩写。

```
[[[helped] someone]]
= λk -> [[[helped] (λm -> [[[someone] (λn -> (k (m n)))))]]
= λk -> [[[helped] (λm -> ((λk' -> ∃x((P x) ∧ (k' x))) (λn -> (k (m n)))))]
→ᵦ λk -> [[[helped] (λm -> ∃x((P x) ∧ (k (m x))))]
= λk -> ((λk' -> (k' Help)) (λm -> ∃x((P x) ∧ (k (m x)))))
→ᵦ λk -> ∃x((P x) ∧ (k (Help x)))

[[[helped someone] everyone]]
= λk -> [[[helped someone] (λm -> [[[everyone] (λn -> (k (m n)))))]]
= λk -> ([[h. s] (λm -> ((λk' -> ∀x((P x) -> (k' x))) (λn -> (k (m n)))))]
→ᵦ λk -> ([[h. s] (λm -> ∀x((P x) -> (k (m x))))]
= λk -> ((λk' -> ∀y((P y) ∧ (k (Help y)))) (λm -> ∀x((P x) -> (k (m x)))))
→ᵦ λk -> ∀y((P y) ∧ ∀x((P x) -> (k ((Help y) x)))))




## 第 12 章习题解答

```
module SolDRAC where
import DRAC
```

- 12.1
- 12.2
- 12.3
- 12.4
- 12.5
- 12.6
- 12.7

## 第 13 章习题解答

```
module SolCAIA where
import List
import CAIA
```

13.1 不，它不会。机器在你自己清点之前就已经清点了钱，所以机器不知道你是否知道金额是否正确。

13.2 第四个人得知他的帽子必须与第三个人的帽子颜色相同，并且前两个人戴的是另一种颜色的帽子。

- 13.3
- 13.4
- 13.5
- 13.6
- 13.7

13.8 两个等价关系的并集不一定本身是等价关系。考虑以下情况：

\( R_a = \{(1, 1), (2, 2), (3, 3), (1, 2), (2, 1)\}, \, R_b = \{(1, 1), (2, 2), (3, 3), (2, 3), (3, 2)\} \).

这两个集合都是等价关系，但它们的并集不是等价关系，因为 \( R_a \cup R_b \) 不是传递的：

\( R_a \cup R_b = \{(1, 1), (2, 2), (3, 3), (1, 2), (2, 1), (2, 3), (3, 2)\} \).

### 13.9

四位智者是 \( a, b, c, d \)。令 \( q_i \) 表示第 \( i \) 位的人戴着 *白色* 帽子。

```
q1,q2,q3,q4 :: Form
q1 = Prop (Q 1); q2 = Prop (Q 2)
q3 = Prop (Q 3); q4 = Prop (Q 4)
```

让我们描绘初始情况，其中第一个人和第三个人的帽子是白色的。为了捕捉每个人所能看到的信息，我们可以使用 `computeAcc` 函数。请注意，列出的命题是每个代理 *没有* 信息的命题：

```
initWise :: EpistM Integer
initWise =
  Mo states
    [a..d]
    valuation
    (computeAcc a states [Q 1, Q 2, Q 3, Q 4] valuation
    ++
    computeAcc b states [Q 2, Q 3, Q 4] valuation
    ++
    computeAcc c states [Q 3, Q 4] valuation
    ++
    computeAcc d states [Q 1, Q 2, Q 3, Q 4] valuation)
    [10]
  where
    states = [0..15]
    valuation = zip states (powerList [Q 1, Q 2, Q 3, Q 4])
```

以下帽子信息公式表示四顶帽子中恰好有两顶是白色的。

```
capsInfo :: Form
capsInfo =
  Disj [Conj [f, g, Neg h, Neg j] |
        f <- [q1, q2, q3, q4],
        g <- [q1, q2, q3, q4] \\ [f],
        h <- [q1, q2, q3, q4] \\ [f,g],
        j <- [q1, q2, q3, q4] \\ [f,g,h],
        f < g, h < j ]
```

这给出：

```
v&[q1,q2,-q3,-q4],&[q1,q3,-q2,-q4],
&[q1,q4,-q2,-q3],&[q2,q3,-q1,-q4],
&[q2,q4,-q1,-q3],&[q3,q4,-q1,-q2]]
```

用帽子信息更新初始模型：

```
mo1 = convert (upd_pa initWise capsInfo)
```

第三个人（c）知道他帽子颜色的陈述：

```
cKnows = Disj [K (Agent c) q3, K (Agent c) (Neg q3)]
```

用第三个人（c）不知道他帽子颜色的信息进行更新：

```
mo2 = convert (upd_pa mo1 (Neg cKnows))
```

现在我们需要检查 b 是否知道他帽子的颜色：

```
bKnows = Disj [K (Agent b) q2, K (Agent b) (Neg q2)]
```

```
test = isTrue mo2 bKnows
```

答案如下：

```
SolCAIA> test
True
```

### 13.10

首先是一些表示基本事实的约定。用 r1 表示 m，r2 表示 a，r3 表示 u。

```
male = Prop (R 1)
adult = Prop (R 2)
unmarried = Prop (R 3)
```

让两个代理是 alice 和 bob。那么初始情况如下：

### 13.11

### 13.12

### 13.13

