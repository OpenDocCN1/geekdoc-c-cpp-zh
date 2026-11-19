

```cpp
if (bv > wv)
    cout << "reduce brake force!" << endl;
else
    cout << "reduce acceleration force!" << endl;
}
void start_engine () {
    float rps, wv, bv;
    rps = wheel_sensor();
    wv = wheel_velocity(rps);
    bv = body_velocity();
    error_detection (wv, bv);
}
void main() {
    start_engine();
}
```

使用模块化设计可以构建非常相似的 Scheme 程序。对于每个 C++ 函数，我们定义一个全局过程。

```scheme
(define mile-inch 63360.0)
(define pi 3.1416)
(define wheel-diameter 15) ; inches
(define wheel-sensor (lambda ()
    (begin (display "get rotations per second: ")
        (read))))
(define wheel-velocity (lambda (rps) ; miles per hour
    (/ (* pi wheel-diameter rps 3600) mile-inch))
(define body-velocity (lambda ()
    (begin (display "get miles per hour: ")
        (read)))
(define error-detection (lambda (bv wv)
    (if (< (abs (- bv wv)) 0.01) ; 0.01 is the tolerance
        (write "no action")
        (if (> bv wv)
            (write "reduce brake force!")
            (write "reduce acceleration force!"))))
(define start-engine (lambda ()
    (error-detection (wheel-velocity (wheel-sensor))
        (body-velocity))))
(define main (lambda ()
    (start-engine)))
(main)
```

仔细审视并比较两种实现，我们得出以下观察。两个程序都由函数（过程）组成。程序和函数的组织方式尽可能相同。然而，这两个程序仍然非常不同：

- Scheme 程序不允许使用变量，且无需声明名称。
- 所有 Scheme 过程都必须返回一个值，而 C++ 函数可以返回也可以不返回值。
- C++ 函数的返回值必须存储在临时变量中，而 Scheme 过程可以直接放置在需要返回值的位置。例如，在这两个程序的“启动引擎”函数中可以清楚地看出这一差异。
- Scheme 程序比 C++ 程序紧凑得多。

上面的 Scheme 程序使用了全局过程，尽管这些过程实际上是局部的。在下面的程序中，四个过程 wheel-sensor、wheel-velocity、body-velocity 和 error-detection 被定义为 let 形式中的局部过程。

```scheme
(define start-engine (lambda ()
(let (
(wheel-sensor (lambda ()
(begin (display "get rotations per second: ")
(read) ))
(wheel-velocity (lambda (rps) ; miles per hour
(let ( (pi 3.1416)
(mile-inch 63360)
(wheel-diameter 15))
(/ (* pi wheel-diameter rps 3600) mile-inch))))
(body-velocity (lambda ()
(begin (display "get miles per hour: ")
(read) ))
(error-detection (lambda (bv wv)
(if (< (abs (- bv wv)) 0.01)
(write "no action")
(if (> bv wv)
(write "reduce brake force!")
(write "reduce acceleration force!")))))
)
(error-detection (wheel-velocity (wheel-sensor))
(body-velocity) )))
(define main (lambda ()
(start-engine)))
(main)
```

## 4.7 递归过程

本节延续了第 2 章中关于此主题的讨论，并使用更多示例来说明理解和编写递归过程的“绝妙四步”抽象方法：

- 1. 制定大小为 n 的问题；
- 2. 找到停止条件和相应的返回值；
- 3. 选择 m 并制定大小为 m 的问题；以及
- 4. 从大小为 m 的问题的假设解构造大小为 n 的问题的解。

在继续本节之前，请先阅读第 2.7 节。“绝妙四步”抽象方法是通用的。它可以应用于不同的编程范式。在本节中，我们使用汉诺塔问题来说明函数式编程范式中的“绝妙四步”抽象方法。

### 1. 制定大小为 n 的问题

我们可以简单地将大小为 n 的问题表述为 hanoi(n) 或前缀表示法中的 (hanoi n)。我们也可以将问题表述为 (hanoitowers n left center right)，允许用户为柱子命名。该函数返回值的解是打印指令（步骤），将 n 个盘子从左柱移动到右柱，使用中心柱作为辅助。

### 2. 找到停止条件和相应的返回值

停止条件是 n = 1。在这种情况下，大小为 1 的问题是 (hanoitowers 1 left center right)，解或返回值是“将盘子从左柱移动到右柱”。

### 3. 选择 m 并制定大小为 m 的问题

由于我们一次只能移动一个盘子，显然在一次迭代中只能将大小减少 1。由于问题中有多个参数，我们有多个大小为 (n–1) 的问题。如第 2.7 节所述，我们需要以下两个大小为 (n–1) 的问题：

- (1) 将 n–1 个盘子从左柱移动到中心柱，使用右柱作为辅助：
  - hanoitowers(n–1, left, right, center)
- (2) 将 n–1 个盘子从中心柱移动到右柱，使用左柱作为辅助：
  - hanoitowers(n–1, center, left, right)

### 4. 构造大小为 n 的问题的解

使用大小为 (n–1) 的问题的解来构造大小为 n 的问题的解。

图 4.7 左侧的文本展示了我们如何基于大小为 (n–1) 和大小为 1 的问题的解来构造大小为 n 的问题的解，即，

```
hanoitowers(n–1, left, right, center)   // move n–1 disks left -> center
hanoitowers(1, left, center, right)     // move 1 disk left -> right
hanoitowers(n–1, center, left, right)   // move n–1 disks center -> right
```

换句话说，大小为 n 的问题的解是：(1) 将 n–1 个盘子从左柱移动到中心柱。我们简单地假设可以做到，因为这是一个大小为 (n–1) 的问题。(2) 将剩余的盘子从左柱移动到右柱。(3) 将 n–1 个盘子从中心柱移动到右柱。

基于讨论，我们可以直接得到解决汉诺塔问题的 Scheme 程序，如下所示。在程序中，我们定义了一个单参数过程 (hanoi n) 作为更简单的用户界面。带有更多参数的过程作为辅助过程给出。

```scheme
(define hanoi (lambda (n) ; define a simpler human-interface
  (hanoitowers n "Left" "Center" "Right")
))
```

```scheme
(define hanoitowers (lambda (n source spare destination)
  (if (= n 1)
      ; stopping condition
      (begin
        (display "move top from ") ; output at stopping condition
        (display source)
        (display " to ")
        (display destination)
        (newline))
      (begin
        ; from size-(n-1) to size-n problem
        (hanoitowers (- n 1) source destination spare)
        (hanoitowers 1 source spare destination)
        (hanoitowers (- n 1) spare source destination))))
```

如果我们调用过程 (hanoi 3)，将得到以下输出，描述如何解决大小为 3 的汉诺塔问题。

```
move top from Left to Right
move top from Left to Center
move top from Right to Center
move top from Left to Right
move top from Center to Left
move top from Center to Right
move top from Left to Right
```

从示例中可以看出，递归过程最重要的思想是：我们简单地假设已经拥有大小为 (n-1) 问题的解，而不需要求解它。为什么有效？因为递归机制实际上会从大小为 1 向上求解问题；也就是说，它会先求解大小为 1 的问题，然后利用大小为 1 的问题的解来构造大小为 2 的问题的解，以此类推。既然我们已经给出了大小为 1 的问题的解，并定义了如何从大小为 (n-1) 找到大小为 n 的问题的解，那么我们基本上已经给出了所有大小问题的解！

## 4.8 在数据类型上定义递归过程

在本节中，我们继续研究递归。我们讨论操作数字、字符、字符串、对和列表的递归过程。本节的目的有两个：理解递归并熟悉 Scheme 中的数据类型。在讨论中，我们可能会也可能不会明确提及编写递归过程的四个步骤。然而，如果你仍然不完全理解编写递归过程的思想，应该仔细阅读这些示例，并尝试识别四个步骤以及过程中的特定于应用程序的部分。

### 4.8.1 数字操作

我们将研究几个操作十进制和二进制数字的递归过程。

