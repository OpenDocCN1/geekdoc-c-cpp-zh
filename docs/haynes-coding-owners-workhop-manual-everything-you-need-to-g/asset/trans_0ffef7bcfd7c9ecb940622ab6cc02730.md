

## 09.

## 示例程序

- 在本节中
- 击球游戏 ...... 114
- 员工目录 ...... 116
- 文本编辑器 ...... 120
- 标题 ...... 120

本书中的大部分代码清单都简短精炼，以便你在学习 Python 的特定功能和技巧时，不会被无关的冗余内容分散注意力。不过，你可能渴望看到一些完整的程序，因此我们在此包含了几个供你研究、修改和在此基础上开发。

所有这些程序都使用本书中介绍的技术，但作为完整示例，并在代码后附带了一些我们会解释的额外片段。我们希望它们能激发你开始编写自己的应用，并欢迎你随意获取任何代码片段并重复使用！

## 示例程序

### 击球游戏

你可以在包含代码清单的 zip 文件中找到此程序（http://haynes.com/en-gb/codingmanual）：它名为 'batandball.py'，你还会在旁边找到球和球拍图像。这是一个简单的演示，详细阐述了我们在清单 111 中创建的简单弹球演示。

不过，这次我们通过在屏幕底部添加一个球拍来稍微增加趣味性。使用光标键将球拍向左和向右移动，并尽量让球留在屏幕上——这样你的分数就会不断上升，并在左上角显示。如果你没接住球，球从屏幕底部掉出去，游戏就结束了！

```
1 import pygame, sys, random
2
3 pygame.init()
4
5 screen = pygame.display.set_mode((640, 480))
6
7 # Set up a new font
8 font = pygame.font.Font(None, 36)
9
10 score = 0
11
12 ball = pygame.image.load("ball.bmp")
13 ball_x = 10
14 ball_y = 10
15 ball_x_speed = 7
16 ball_y_speed = 7
17
18 bat = pygame.image.load("bat.bmp")
19 bat_x = 260
20 bat_y = 430
21
22 while 1:
23 for event in pygame.event.get():
24 if event.type == pygame.QUIT:
25 sys.exit()
26
27 score += 1
28
29 # Check for arrow key presses.
30 # and move bat accordingly.
31 pressed = pygame.key.get_pressed()
32 if pressed[pygame.K_RIGHT] and bat_x < 512:
33 bat_x += 15
34 if pressed[pygame.K_LEFT] and bat_x > 0:
35 bat_x -= 15
36
37 ball_x += ball_x_speed
38 ball_y += ball_y_speed
39
40 # Collision detection code
41 if ball_x > bat_x and ball_x < bat_x + 112 and ball_y > 400:
42 ball_y_speed = -(random.randint(5, 15))
43
44 if ball_x > 610: ball_x_speed = -(random.randint(5, 15))
45 if ball_y < 450: break
46 if ball_x < 0: ball_x_speed = random.randint(5, 15)
47 if ball_y < 0: ball_y_speed = random.randint(5, 15)
48
49 screen.fill((240, 255, 255))
50
51 # Generate and render score text
52 scoretext = font.render("Score: " + str(score), 1, (30, 30, 30))
53 screen.blit(scoretext, (10, 10))
54
55 screen.blit(ball, (ball_x, ball_y))
56 screen.blit(bat, (bat_x, bat_y))
57
58 pygame.display.flip()
59 pygame.time.wait(10)
60
61 print("Your score was:", score)
```

![](img/1ce1cfa4b66d7134704755403865ddaf_116_0.png)

在此我们介绍了几个要点。在第 8 行，我们设置了一个字号为 36 的字体。请注意，我们将名称设置为 'None'，这告诉 Pygame 使用任何可用的字体（其默认字体）。这是确保你的游戏完全跨平台的好方法——即它们可以在 Windows、macOS 和 Linux 上运行而不会出现任何问题。如果你开始尝试使用特定于系统的字体，以后可能会遇到困难。

第 31 到 35 行处理用户输入。我们检查用户是否按下了左或右光标键，然后分别将球拍向左或向右移动 15 像素。我们还进行了一些检查，以确保球拍不能完全移出屏幕。有关可以在 Pygame 中扫描的键的完整列表，请参见 www.pygame.org/docs/ref/key.html。

第 41 和 42 行负责碰撞检测；也就是说，检查球是否击中了球拍，如果是，则将球的垂直速度改为负值。看看这里的代码，你可以看到我们检查球的位置是否在球拍顶部附近，同时要记住球宽 32 像素，球拍宽 128。这个碰撞检测代码非常简单，没有考虑球来的角度——但它能完成任务。

还要注意在第 42、44、46 和 47 行使用随机数来生成球的速度。这纯粹是为了让游戏更有趣，因为玩家不会知道球碰到墙壁后会如何反弹！在第 42 和 44 行，我们生成 -5 到 -15 之间的负速度，而在其他行上，我们生成 5 到 15 之间的正速度。与弹球演示一样，这些值会在主游戏循环的每次迭代中添加到球的位置上。

在第 52 和 53 行，我们生成分数文本字符串（包括 'score' 变量的内容）并显示它。最后，一旦游戏结束，我们就在命令行上打印最终得分。

## 示例程序

### 员工目录

我们在本书中几次使用了员工目录示例——现在是时候创建一个完整的程序了，使用 OOP、pickling、列表、数据存储以及我们探索的许多其他技术。你可以在 zip 文件中找到它，名为 'employeedir.py'，请浏览一下，然后查看此处清单下方的解释。要运行此程序，你需要安装 'dill' 模块，因此请先输入此命令：'pip3 install dill'。

```
1 import sys, os
2
3 import dill as pickle
4
5 class Employee(object):
6     def __init__(self, passed_name, passed_number, passed_comment):
7         self.name = passed_name
8         self.number = passed_number
9         self.comment = passed_comment
10
11    def find(self, search_term):
12        if self.name.lower().find(search_term.lower()) != -1:
13        elif self.number.lower().find(search_term.lower()) != -1:
14        elif self.comment.lower().find(search_term.lower()) != -1:
15        else:
16            return 0
17
18    def show(self):
19        print("Name: ", self.name)
20        print("Number: ", self.number)
21        print("Comment: ", self.comment)
22
23    def load_data(filename):
24        try:
25            global employees
26            file_data = open(filename, "rb")
27            employees = pickle.load(file_data)
28            print("\nData loaded - hit enter to continue...")
29            file_data.close()
30        except OSError as err:
31            print("File couldn't be opened.")
32            print(err)
33            sys.exit(1)
34
35 def save_data(filename):
36    try:
37        global employees
38        file_data = open(filename, "wb")
39        pickle.dump(employees, file_data)
40        file_data.close()
41        print("\nData saved - hit enter to continue...")
42    except OSError as err:
43        print("File couldn't be saved.")
44        print(err)
45        input("\nHit enter to continue...")
46
47 employees = []
48 choice = 0
49
50 if len(sys.argv) == 1:
51     print("No filename specified - starting with empty data.")
52     input("Hit enter to continue...")
53 else:
54     load_data(sys.argv[1])
55
56 while choice != 6:
57     if sys.platform == "win32":
58         os.system("cls")
59     else:
60         os.system("clear")
61
62     print("===== Employee Directory Manager 2.0 =====")
63     print("1. List employees")
64     print("2. Add employee")
65     print("3. Delete employee")
66     print("4. Search employees")
67     print("5. Save data")
68     print("6. Exit")
69
70     choice = int(input("\nEnter your choice: "))
71
72     if choice == 1:
73         for x in range(0, len(employees)):
74             print("\nEmployee number: ", x + 1)
75             employees[x].show()
76         input("\nHit enter to continue...")
77
78     elif choice == 2:
79         name = input("\nEnter employee name: ")
80         number = input("Enter employee number: ")
81         comment = input("Enter employee comment: ")
82         employees.append(Employee(name, number, comment))
```

