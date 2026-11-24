

## 传统微控制器方法

为了便于理解，让我们看看传统的低功耗/廉价微控制器将如何实现这个奇妙的游戏。大部分时间都花在将图像绘制到电视屏幕上。垂直同步通常是处理游戏中除视频以外的任何内容（例如采样手柄、声音、游戏逻辑、网络等）的时机。如果你不熟悉游戏编程，垂直同步是电视上电子枪从屏幕底部摆动到顶部的时间。

如果程序员足够聪明，在行同步期间也有一些时间（虽然很短）。同样，如果你不熟悉游戏编程，行同步是指电视的电子枪从显像管的最右侧摆动到最左侧以绘制下一行的时间。行同步通常用于确定下一行要写入什么数据，因此在此期间进行任何游戏逻辑、声音、手柄采样等通常都不切实际。需要注意的是，将图像写入电视的时序非常精确。即使相差一个时钟周期，也可能导致图像失真或根本没有图像。因此，在绘制图像时不能使用中断，因为这会影响视频时序。

虽然这些实现本身没有问题，但游戏程序员受到限制，因为他或她唯一可用的时间是垂直同步期间。当我们考虑诸如两名玩家得分均为四且在同一视频帧内按下按钮会发生什么等情况时，事情也开始变得复杂。请记住，我们要等到垂直同步才能检查手柄和 EtherX。所以如果两者都在同一帧内发生，我们将无法知道谁实际获胜。看起来它们似乎同时发生了，游戏逻辑将被迫宣布平局。

## 使用 Propeller 的多核方法

相比之下，Propeller 不需要等到垂直同步才能采样手柄、检查 EtherX 卡、播放新声音等。所有这些事情都在不同的 cog 中并行发生，且彼此完全独立。让我们来看看“按键猛按”代码，并讨论实现中的一些重要点。

简单来说，让我们来分解一下各个 cog 将处理什么。

- Cog 0—默认启动到 Spin 解释器，并将启动我们的 I/O 外设驱动程序并处理游戏逻辑
- Cog 1—手柄（NES 控制器）驱动程序
- Cog 2—EtherX SPI 驱动程序
- Cog 3—TV 驱动程序（NTSC）
- Cog 4—图形驱动程序；提供在电视上绘制图形和显示文本等方法
- **Cog 5**—监控手柄按钮，并在按下按钮时通过 EtherX 卡将新得分传输给对手
- **Cog 6**—不断轮询 EtherX 卡以确定是否有来自对手的得分更新

以下是 Cog 0 的游戏逻辑代码。这是在我们启动所有驱动程序、初始化视频、初始化 EtherX 卡等之后的代码。

```
'Initialize game variables
winloss := 0
player_score := 0
opp_score := 0
score_change := 0

'Create a new lock to manage the EtherX card between cogs
eth_lock := locknew

'Start the gamepad monitor in a new COG
cognew(MonitorButtons, @cog_stack[0])

'Start the ethernet monitor in a new COG
cognew(MonitorEthernet, @cog_stack[128])

'////////////////////////////////////////////////////////////////////////////////
'Begin the game loop
'////////////////////////////////////////////////////////////////////////////////
'Draw the playing field.
gr.clear

gr.colorwidth(3,3)
gr.textmode(6,6,6,0)
gr.text(50,60,@pscore)

gr.colorwidth(3,3)
gr.textmode(6,6,6,0)
gr.text(170,60,@oscore)

repeat
  if(score_change == 1)
    'Clear the score_change variable
    score_change := 0

    'Display the new scores
    gr.clear

    gr.colorwidth(3,3)
    gr.textmode(6,6,6,0)

    pscore[0] := $30 + player_score
    gr.text(50,60,@pscore)
    gr.colorwidth(3,3)
    gr.textmode(6,6,6,0)
    oscore[0] := $30 + opp_score
    gr.text(170,60,@oscore)

    if (winloss == 1)
        gr.colorwidth(1,2)
        gr.textmode(4,4,6,0)
        gr.text(25,140,@vic)
    elseif winloss == 2
        gr.colorwidth(2,2)
        gr.textmode(4,4,6,0)
        gr.text(40,140,@def)
```

repeat 关键字表示游戏的主循环。score_change 变量是一个全局变量，当玩家按下按钮时会由 Cog 5 更改，或者当对手因为按下按钮而向我们发送得分更新时会由 Cog 6 更改。我们所做的就是清除屏幕并在屏幕上绘制新的得分。然后我们检查另一个名为 win_loss 的全局变量，它初始化为 0，如果我们获胜则由 Cog 5 设置为 1，如果我们失败则由 Cog 6 设置为 2。如果我们获胜，除了显示得分外，还会显示“Victory”；如果我们失败，则显示“Defeat。”

你可以在代码中看到，我们如何使用 cognew 关键字在新 cog 中开始执行方法。MonitorButtons 方法和 MonitorEthernet 方法都将在新 cog 中开始执行。实际上，Spin 解释器将被加载到两个新 cog 中，它们将开始在主内存中的位置执行 Spin 指令。以下是这两个方法的代码清单：

### PUB MonitorButtons

```
'This routine will run in another cog and monitor the gamepad.
'It runs as a continuous loop waiting for player to push any button.

repeat

'Wait for the player to stop pushing on the pad
repeat until (pad.read & $ff == 0)

'Debounce button
waitcnt(cnt + $100000)

'Wait for the player to push something on the pad
repeat until (pad.read & $ff <> 0)

'Increment player score
player_score += 1

'Determine if we have won
if(winloss == 0 and player_score == 5)
  winloss := 1

'Grab the ethernet lock and send new score to opponent
repeat while(lockset(eth_lock) == true)
  eth.TX(player_score, 4)
  lockclr(eth_lock)

'Set the score_change variable
score_change := 1

'Debounce button
waitcnt(cnt + $100000)
```

```
PUB MonitorEthernet | UDP_Header0, UDP_Header1, data

'This routine will run in another cog and monitor the network.
'It runs as a continuous loop waiting for data from the opponent
'over the EtherX card.

repeat

'Grab the ethernet lock
repeat while(lockset(eth_lock) == true)

'If read_rsr > 0 then there is data in the EtherX card for us.
if(eth.read_rsr > 0)

'We are making a dangerous assumption here that the
'only data to have arrived is the data from the other
'HYDRA and we KNOW that it will send 1 words of data.
'Note here however, that we read 3 words. This is because
'when the W5100 reads UDP data the UDP header is included
'in the data. The UDP header is 8 bytes (two longs) so we
'read two longs of data which we junk. Then we read the data
'we care about.

eth.RX(@UDP_Header0, 4, false)
eth.RX(@UDP_Header1, 4, false)
eth.RX(@data, 4, false)

lockclr(eth_lock)

'Set the opponents score to the data received
opp_score := data

'Determine if we lost
if(winloss == 0 and opp_score == 5)
    winloss := 2
'Set the score_change variable
score_change := 1
else
    lockclr(eth_lock)
```

关于多核网络还有最后一个话题需要讨论。你会注意到，我们在 Cog 0 中使用 locknew 关键字创建了一个锁。资源管理是多核处理中一个巨大的问题。举例来说，假设两个核心都想写入串行端口（在我们的例子中是 SPI）。首先，两个核心不能同时写入。在 Propeller 这样的架构中尤其如此（没有专用的串行逻辑，如 UART），核心需要通过位操作来控制 I/O。需要一种机制，让一个核心知道某个特定资源是否正在被其他核心使用。解决这个问题的一种方法是使用称为信号量的东西。

以我们的串行端口示例为例，如果一个核心想要向串行端口发送数据，它首先会查看对应的串行端口信号量是否可用。如果可用，核心就会“抢占”它。一旦核心抢占了信号量，它会一直保留直到释放，然后核心就可以向串行端口发送数据，知道另一个核心不会覆盖输出。数据在串行端口上输出后，核心需要“释放”信号量，以便另一个核心在需要时可以使用串行端口。

> > 如果一个核心抢占了信号量，它必须在某个时刻释放它
> >
> > 这一点很重要，因为如果另一个核心在等待该信号量可用时处于阻塞状态（不运行任何其他内容），而该信号量永远不会变得可用，因为之前的所有者从未释放它，那么你就有问题了。

Propeller 将这些信号量称为“锁”。虽然名称不同，但概念是相同的。请注意，在代码中，当按下按钮时，我们需要通过 EtherX 卡将更新后的得分发送给对手。但我们需要确保 MonitorEthernet 方法没有先与 EtherX 通信。所以我们等待抢占 eth_lock，这是我们专门用于管理与 EtherX 卡通信的锁。当 lockset 返回 true 时，我们知道我们已经抢占了锁。同样请注意，当我们完成向对手发送更新后的得分后，我们会立即使用 lockclr 释放锁。同样，在 MonitorEthernet 方法中，我们在检查是否有来自对手的数据之前抢占锁，并尽快释放它，以便在需要时给 MonitorButtons 方法访问 EtherX 的机会。

