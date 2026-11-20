
- 30 如果检测到碰撞，则交换两个球的 x 和 y 速度值。球不仅会相互弹开，较慢的球还会加速，较快的球则会减速。

- 37 如果检测到碰撞，则执行 break 语句，以防止检测与多个球的碰撞。如果没有这个 break 语句，涉及超过两个球的碰撞通常会导致非常奇怪的行为。尝试删除 break 语句以查看会发生什么。（即使有这个 break 语句，球有时也会以意想不到的方式行为。我认为看着挺有趣，不过，我又很容易被逗乐。）

- 40 此方法的其余部分与之前的版本不同，主要是因为在同时检查与组件边缘和其他球的碰撞时，球总有机会同时与边缘和另一个球发生碰撞。因此，检查边缘碰撞的 if 语句会强制 x 和 y 速度值为适当的负数或正数。

## 玩游戏

将动画程序转变为游戏程序的关键是通过鼠标或键盘添加用户交互。无论哪种方式，技术都是一样的：你添加事件监听器来处理键盘或鼠标事件。然后，在事件监听器中，根据用户的操作对游戏精灵进行适当更改。

假设你想创建一个用户可以通过拖动鼠标来回移动的挡板。要做到这一点，只需添加一个鼠标移动监听器，并将鼠标指针的 x 位置保存在表示挡板左上角的实例变量中。以下是以匿名内部类编写的实现此功能的代码：

```
addMouseMotionListener(new MouseMotionAdapter()
{
    public void mouseMoved(MouseEvent e)
    {
        paddle_x = e.getX() - 30;
    }
});
```

将此代码放在绘制动画的组件的构造函数中。（请注意，这里我从 x 位置减去了 30。我这样做是因为挡板的宽度是 60，我希望鼠标位置是挡板的中心，而不是左边缘。）

将鼠标指针的位置存储在实例变量中后，你可以在 paint 方法中使用它来绘制挡板。以下是一个示例：

```
Shape paddle = new Rectangle2D.Float(
    paddle_x, 360, 60, 8);
g2.setColor(Color.BLACK);
g2.fill(paddle);
```

挡板被绘制为 60 x 8 像素的黑色矩形。当用户将鼠标指针移动到小程序上方时，挡板会随鼠标指针一起移动。

为了展示如何将此技术融入玩简单游戏的程序中，清单 4-6 显示了一个类似乒乓球的简单游戏的完整代码，其中球四处弹跳，用户试图用挡板击打它。每次用户击中球时，根据球当时移动的速度获得积分。如果用户未击中球，则扣除 1,000 分，并用一个具有随机速度和轨迹的新球替换它。

为了给这个诚然无聊的游戏增加一点趣味性，玩家可以在球击中瞬间快速移动鼠标指针来给球施加旋转（English）。当程序检测到这一时刻时，球会改变颜色，其 x 速度增加 50%。因此，球会以倾斜的角度从挡板弹开并增加速度。玩家每次击球得分更多，但当然，当球速度更快时，就更难击中了。

图 4-3 显示了该程序的运行情况。如你所见，我已经变得相当擅长了。

![](img/a7a3ea72276c112c1453bb006c12f3e8_904_0.png)

图 4-3：NotPong 游戏运行情况。

## 清单 4-6：NotPong 程序

```
import java.applet.*;
import java.awt.*;
import java.awt.event.*;
import java.applet.AudioClip;
import java.awt.geom.*;
import java.util.concurrent.*;

public class NotPong extends JApplet
{
    public static final int WIDTH = 400;
    public static final int HEIGHT = 400;

    private PaintSurface canvas;

    public void init()
    {
        this.setSize(WIDTH, HEIGHT);
        canvas = new PaintSurface();
        this.add(canvas, BorderLayout.CENTER);
        ScheduledThreadPoolExecutor executor =
            new ScheduledThreadPoolExecutor(1);
        executor.scheduleAtFixedRate(new AnimationThread(this),
            0L, 20L, TimeUnit.MILLISECONDS);
    }
}

class AnimationThread implements Runnable
{
    JApplet c;

    public AnimationThread(JApplet c)
    {
        this.c = c;
    }

    public void run()
    {
        c.repaint();
    }
}

class PaintSurface extends JComponent
{
    int paddle_x = 0;
    int paddle_y = 360;

    int score = 0;
    float english = 1.0f;

    Ball ball;

    Color[] color = {Color.RED, Color.ORANGE,
        Color.MAGENTA, Color.ORANGE,
        Color.CYAN, Color.BLUE};

    int colorIndex;

    public PaintSurface()
    {
        addMouseMotionListener(new MouseMotionAdapter()
```

```
{
    if (e.getX() > 30 - paddle_x + 5)
        english = 1.5f;
    else if (e.getX() < 10 - paddle_x - 5)
        english = -1.5f;
    else
        english = 1.0f;
    paddle_x = e.getX() - 10;
});
});
ball = new Ball(20);
}
```

```
public void paint(Graphics g)
{
    Graphics2D g2 = (Graphics2D)g;
    g2.setRenderingHint(
        RenderingHints.KEY_ANTIALIASING,
        RenderingHints.VALUE_ANTIALIAS_ON);
    Shape paddle = new Rectangle2D.Float(
        paddle_x, paddle_y, 20, 8);
    g2.setColor(color[colorIndex & 6]);
    if (ball.intersects(paddle_x, paddle_y, 60, 8) && ball_y_speed > 0)
    {
        ball_y_speed = -ball_y_speed;
        ball_x_speed += (int) (ball_x_speed * english);
        if (colorIndex++ < 6)
            score += Math.abs(ball_x_speed * 10);
    }
    if (ball.getY() + ball.getHeight()
        >= NotPong.HEIGHT)
    {
        ball = new Ball(20);
        score = 1000;
        colorIndex = 0;
    }
    ball.move();
    g2.fill(ball);
    g2.setColor(Color.BLACK);
    g2.fill(paddle);
    g2.drawString("Score: " + score, 250, 20);
}
}
```

```
class Ball extends Ellipse2D.Float
{
```

## 清单 4-6（续）

```
public int x_speed, y_speed;
private int d;
private int width = NotPong.WIDTH;
private int height = NotPong.HEIGHT;

public Ball(int diameter)
{
    super((int)(Math.random() * NotPong.WIDTH - 20) + 1),
          0, diameter, diameter);
    this.d = diameter;
    this.x_speed = (int)(Math.random() * 5 + 5);
    this.y_speed = (int)(Math.random() * 5 + 5);
}

public void move()
{
    if (super.x < 0 || super.x > width - d)
        x_speed = -x_speed;
    if (super.y < 0 || super.y > height - d)
        y_speed = -y_speed;
    super.x += x_speed;
    super.y += y_speed;
}
}
```

以下段落详细解释了该程序的工作原理：

- 8 与本章中的其他示例一样，NotPong 类扩展了 JApplet。不过，只需进行一些小更改，即可使该程序作为独立的 Swing 应用程序运行。

- 16 启动小程序时会调用 init 方法。它设置小程序的大小，创建一个新的 PaintSurface 对象并将其添加到小程序中，然后创建并启动控制动画的线程。

- 27 该程序中的 AnimationThread 类与本章中其他程序中的相同。该线程被安排每 20 毫秒执行一次。在线程的 run 方法内部，repaint 方法强制动画自行更新。

- 42 PaintSurface 类扩展了 JComponent。它提供了绘制动画的表面。

- 44 这些实例变量定义了挡板的初始位置。

- 47 这些实例变量跟踪得分和施加到球上的旋转（English）。旋转最初设置为 1.0，但（如你稍后所见），如果用户在击球时快速移动挡板，它会变为 -1.5 或 1.5。

- 50 这个实例变量表示球。
