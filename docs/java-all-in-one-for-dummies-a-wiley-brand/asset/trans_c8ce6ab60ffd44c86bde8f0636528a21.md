

在对 x 和 y 速度值进行反弹调整后，接下来的两条语句会移动球。如果 x_speed 是正数，球向右移动；如果是负数，球向左移动。同样，如果 y_speed 是正数，球向下移动；如果是负数，球向上移动。

这些行在球的新位置绘制球。

## 让一堆球弹跳

大多数游戏都需要你动画化不止一个精灵。例如，屏幕上可能同时出现多个球，或者游戏中可能有球以外的精灵。因此，paint 方法需要能够移动和绘制多个精灵。

实现这一点的方法之一是为要动画化的精灵创建一个类，并将该类的实例添加到数组列表或其他集合中。然后，paint 方法可以使用循环来移动和绘制集合中的每个精灵。

### 创建 Ball 类

要添加动画化多个球的功能，首先添加一个表示单个球的类，如清单 4-3 所示。

### 清单 4-3：Ball 类

```java
class Ball extends Ellipse2D.Float
{
   private int x_speed, y_speed;
   private int d;
   private int width = BallRoom.WIDTH;
   private int height = BallRoom.HEIGHT;

   public Ball(int diameter)
   {
      super((int) Math.random() * (BallRoom.WIDTH - 20) + 1,
            (int) (Math.random() * (BallRoom.HEIGHT - 20) + 1),
            diameter, diameter);
      this.d = diameter;
      this.x_speed = (int) (Math.random() * 5 + 1);
      this.y_speed = (int) (Math.random() * 5 + 1);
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

以下段落指出了该程序的重点：

- 由于球本质上是一个带有少量额外特征的椭圆，因此该类扩展了 Ellipse2D.Float 类。以这种方式实现 Ball 类的一个优点是，你可以直接将 Ball 对象传递给 draw 和 fill 方法来绘制球。

- Ball 类定义了五个私有实例变量，分别表示 x 和 y 速度、球的直径，以及动画化球所在的组件的宽度和高度。请注意，球的 x 和 y 位置没有实例变量。因为 Ellipse2D.Float 类已经跟踪其 x 和 y 位置，所以当你需要这些值时，只需使用超类的 x 和 y 字段即可。

- Ball 类定义了一个单一的构造函数，接受要创建的球的直径作为参数，但随机计算其他值。因此，你可以多次调用 Ball 构造函数来创建多个球，每个球都有不同的起始位置和轨迹。

- Ball 类还有一个 move 方法，可以调用它来移动球。首先，如果球碰到边缘，该方法会调整球的轨迹。然后，它只需将 x_speed 和 y_speed 的值添加到超类的 x 和 y 字段中。

## 动画化随机球

有了 Ball 类后，清单 4-4 显示了 PaintComponent 类的一个版本，它创建一个包含十个随机放置球的数组列表，然后在 paint 方法中绘制每个球。

### 清单 4-4：弹跳球的 PaintSurface 类

```java
import java.util.ArrayList;

class PaintSurface extends JComponent
{
    public ArrayList<Ball> balls = new ArrayList<Ball>();

    public PaintSurface()
    {
       for (int i = 0; i < 10; i++)
          balls.add(new Ball(20));
    }

    public void paint(Graphics g)
    {
       Graphics2D g2 = (Graphics2D)g;
       g2.setRenderingHint(
          RenderingHints.KEY_ANTIALIASING,
          RenderingHints.VALUE_ANTIALIAS_ON);
       g2.setColor(Color.RED);
       for (Ball ball : balls)
       {
          ball.move();
          g2.fill(ball);
       }
    }
}
```

该类首先声明一个名为 balls 的实例变量，用于保存要动画化的球。然后，在构造函数中，它使用 for 循环创建十个球并将它们添加到集合中。在 paint 方法中（每 20 毫秒调用一次），使用 for 循环调用每个球的 move 方法，然后将球传递给 fill 方法在组件上绘制它。

图 4-2 显示了该程序的运行情况，10 个球在屏幕上随机弹跳。如果你觉得大胆，可以尝试更改 PaintComponent 构造函数中的 for 语句，使其创建 100 个球而不是 10 个。小小的小程序窗口会变得非常拥挤！

![图 4-2：一个充满弹跳球的房间。](img/a7a3ea72276c112c1453bb006c12f3e8_900_0.png)

## 创建可碰撞的球

本章前面所示的 Ball 类创建的球有一个略显不现实的行为：它们彼此是透明的。如果两个球恰好同时到达同一位置，它们会直接穿过对方而毫无察觉。

如果你想创建既能彼此弹跳又能弹离墙壁的球，你只需要修改 Ball 类的 move 方法。只需获取包含所有其他球的集合的引用，并检查每个球，看当前球是否击中了任何其他球。如果是，相应地调整每个球的轨迹。

清单 4-5 显示了一个 Ball 类的版本，其中球会彼此弹跳。

### 清单 4-5：处理碰撞的 Ball 类

```java
class Ball extends Ellipse2D.Float
{
    public int x_speed, y_speed;
    private int d;
    private int width = BallRoom.WIDTH;
    private int height = BallRoom.HEIGHT;
    private ArrayList<Ball> balls;

    public Ball(int diameter, ArrayList<Ball> bballs)
    {
        super((int) (Math.random() * (BallRoom.WIDTH - 20) + 1),
              (int) (Math.random() * (BallRoom.HEIGHT - 20) + 1),
              diameter, diameter);
        this.d = diameter;
        this.x_speed = (int) (Math.random() * 5 + 1);
        this.y_speed = (int) (Math.random() * 5 + 1);
        this.balls = bballs;
    }

    public void move()
    {
        // detect collision with other balls
        Rectangle2D r = new Rectangle2D.Float(
            super.x, super.y, d, d);
        for (Ball b : balls)
        {
            if (b != this)
            if (b.intersects(r))
            {
                // on collision, the balls swap speeds
                int temp_x = x_speed;
                int temp_y = y_speed;
                x_speed = b.x_speed;
                y_speed = b.y_speed;
                b.x_speed = temp_x;
                b.y_speed = temp_y;
                break;
            }
        }

        if (super.x < 0)
        {
           super.x = 0;
           x_speed = Math.abs(x_speed);
        }
        else if (super.x > width - d)
        {
           super.x = width - d;
           x_speed = -Math.abs(x_speed);
        }
        if (super.y < 0)
        {
           super.y = 0;
           y_speed = Math.abs(y_speed);
        }
        else if (super.y > height - d)
        {
           super.y = height - d;
           y_speed = -Math.abs(y_speed);
        }
        super.x += x_speed;
        super.y += y_speed;
    }
}
```

以下行描述了 Ball 类此版本的要点：

- 构造函数接受保存球的数组列表的引用。Ball 类需要此列表，以便每个球可以确定是否击中了任何其他球。数组列表的引用保存在名为 balls 的实例变量中。

请注意，由于对构造函数做了此更改，你还需要修改 PaintSurface 类中的一行。具体来说，你需要将清单 4-4 中的第 10 行更改为：

```java
balls.add(new Ball(20, balls));
```

- move 方法首先从当前球创建一个矩形。（你稍后会看到这个矩形是如何使用的。）然后，它使用 for 循环检查与 balls 数组列表中每个球的碰撞。

- 对于每个球，if 语句测试两个条件。首先，通过检查 b == this 排除当前球。如果你允许球与自身碰撞，球将处于持续碰撞状态，永远无法移动。

接下来，if 语句通过调用 intersects（由 Shape 接口定义的方法）来检查当前球是否与其他球发生碰撞。此方法接受一个矩形对象，如果形状与指定矩形的任何部分相交，则返回 true。for 循环开始前创建的矩形对象用作此方法的参数。（请注意，此碰撞测试并不完美；它有时会将擦边球视为碰撞。但这已经足够了。）

