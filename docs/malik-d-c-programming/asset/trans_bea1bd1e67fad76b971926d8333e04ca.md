
```cpp
case 4:
    cout << "Enter the title: ";
    getline(cin, title);
    cout << endl;

    if (dvdList.dvdSearch(title))
    {
        if (dvdList.isDVDAvailable(title))
            cout << title << " is currently in "
                 << "stock." << endl;
        else
            cout << title << " is currently out "
                 << "of stock." << endl;
    }
    else
        cout << "The store does not carry " << title
             << endl;
    break;

case 5:
    dvdList.dvdPrintTitle();
    break;

case 6:
    dvdList.inorderTraversal();
    break;

default: cout << "Invalid selection." << endl;
} //end switch

displayMenu(); //display the menu
cout << "Enter your choice: ";
cin >> choice; //get the next request
cin.ignore(100, '\n'); //ignore the remaining
     //characters in the line
cout << endl;
//end while

return 0;
}

void createDVDList(ifstream& infile,
                   dvdBinaryTree& dvdList)
{
    string title;
    string star1;
    string star2;
    string producer;
    string director;
    string productionCo;
    int inStock;

    dvdType newDVD;
    getline(infile, title);
    while (infile)
    {
        getline(infile, star1);
        getline(infile, star2);
        getline(infile, producer);
        getline(infile, director);
        getline(infile, productionCo);
        infile >> inStock;
        infile.ignore(100, '\n');
        newDVD.setDVDInfo(title, star1, star2, producer,
                          director, productionCo, inStock);
        dvdList.insert(newDVD);
        getline(infile, title);
    } //end while
} //end createDVDList

void displayMenu()
{
    cout << "Select one of the following:" << endl;
    cout << "1: To check whether the store carries a "
         << "particular DVD." << endl;
    cout << "2: To check out a DVD." << endl;
    cout << "3: To check in a DVD." << endl;
    cout << "4: To check whether a particular DVD is "
         << "in stock." << endl;
    cout << "5: To print only the titles of all the DVDs."
         << endl;
    cout << "6: To print a list of all the DVDs." << endl;
    cout << "9: To Exit" << endl;
}
```

## 快速复习

- 1. 二叉树要么为空，要么具有一个称为根节点的特殊节点。如果树非空，根节点有两组节点，称为左子树和右子树，且左子树和右子树也是二叉树。
- 2. 二叉树的节点包含两个链接。
- 3. 如果二叉树中的节点没有左孩子和右孩子，则称为叶子节点。
- 4. 如果存在从 U 到 V 的分支，则节点 U 称为节点 V 的父节点。
- 5. 二叉树中从节点 X 到节点 Y 的路径是节点序列 X0、X1、...、Xn，满足 (a) X = X0，Xn = Y，且 (b) 对于所有 i = 1、2、...、n，Xi-1 是 Xi 的父节点。也就是说，存在从 X0 到 X1、X1 到 X2、...、Xn-1 到 Xn 的分支。
- 6. 二叉树中路径的长度是该路径上的分支数。
- 7. 二叉树中节点的层次是从根到该节点的路径上的分支数。
- 8. 二叉树根节点的层次为 0，根节点子节点的层次为 1。
- 9. 二叉树的高度是从根到叶子的最长路径上的节点数。
- 10. 在中序遍历中，二叉树的遍历方式如下：
  - a. 遍历左子树。
  - b. 访问节点。
  - c. 遍历右子树。
- 11. 在先序遍历中，二叉树的遍历方式如下：
  - a. 访问节点。
  - b. 遍历左子树。
  - c. 遍历右子树。
- 12. 在后序遍历中，二叉树的遍历方式如下：
  - a. 遍历左子树。
  - b. 遍历右子树。
  - c. 访问节点。
- 13. 二叉查找树 T 要么为空，要么：
  - i. T 具有一个称为根节点的特殊节点；
  - ii. T 有两组节点，LT 和 RT，分别称为 T 的左子树和右子树；
  - iii. 根节点中的键大于左子树中的每个键且小于右子树中的每个键；并且
  - iv. LT 和 RT 是二叉查找树。
- 14. 要删除二叉查找树中同时拥有非空左子树和右子树的节点，首先定位其直接前驱，然后将前驱的信息复制到该节点，最后删除前驱。

## 练习

练习末尾括号中的数字指的是章节开头列出的学习目标。

- 1. 判断下列陈述的正误。
  - a. 二叉树必须非空。(1, 2)
  - b. 根节点的层次为 0。(1, 2)
  - c. 如果一棵树只有一个节点，则树的高度为 0，因为层数为 0。(2)
  - d. 二叉树中节点的层次是从根到该节点的路径上的分支数。(2)
  - e. 二叉树的中序遍历总是按升序输出数据。(3)
  - f. 在二叉树的先序遍历中，节点在访问左子树和右子树之前被访问。(3)
  - g. 在二叉查找树中，节点中的数据大于其左孩子中的数据（如果有的话）。(5)
  - h. 在二叉查找树中，节点的左子树和右子树都是二叉查找树。(5)
  - i. 要在二叉查找树中插入新项，首先搜索二叉查找树并找到新项应插入的位置。(7)
  - j. 通常，使用栈来实现二叉树中的非递归遍历算法。(8)
  - k. 在 C++ 中，没有任何括号的函数名被视为函数指针。(9)

- 2. 有四个节点的不同二叉树共有 14 棵。画出所有这些二叉树。(1, 2)

图 19-13 的二叉树将用于练习 3 至 20。

![](img/aa84ba351d82a9d82a66bc1df372151c_1449_0.png)

图 19-13 练习 3 至 20 的图

- 3. 找出 L_A，即 A 的左子树中的节点。(1, 2)
- 4. 找出 R_A，即 A 的右子树中的节点。(1, 2)
- 5. 找出 L_B，即 B 的左子树中的节点。(1, 2)
- 6. 找出 R_B，即 B 的右子树中的节点。(1, 2)
- 7. 找出 L_E，即 E 的左子树中的节点。(1, 2)
- 8. 找出根为 A 的树的高度。(1, 2)
- 9. 找出根为 D 的树的高度。(1, 2)
- 10. 找出节点 M 的层次。(1, 2)
- 11. 找出根为 C 的树的高度。(1, 2)
- 12. 找出节点 K 的层次。(1, 2)
- 13. 找出节点 F 的层次。(1, 2)
- 14. 找出根为 A 的二叉树中的叶子节点数。(1, 2)
- 15. 找出根为 C 的二叉树中的叶子节点数。(1, 2)
- 16. 列出根为 E 的二叉树中的叶子节点。(1, 2)
- 17. 列出从节点 A 到节点 P 的路径上的节点。(1, 2)
- 18. 按中序序列列出该二叉树的节点。(3)
- 19. 按先序序列列出该二叉树的节点。(3)
- 20. 按后序序列列出该二叉树的节点。(3)

图 19-14 的二叉查找树将用于练习 21 至 25。（注：这些练习相互独立。）

![](img/aa84ba351d82a9d82a66bc1df372151c_1450_0.png)

图 19-14 练习 21 至 25 的图

- 21. 列出从 info 为 68 的节点到 info 为 90 的节点的路径。(2, 5)
- 22. 将一个 info 为 58 的节点插入树中。列出函数 insert 在插入 58 时访问的节点。插入 58 后重新绘制树。(7)
- 23. 删除节点 60 并重新绘制二叉树。(7)
- 24. 按顺序删除节点 50 和 95。每次删除后重新绘制二叉树。(7)
- 25. 删除节点 75 并重新绘制二叉树。(7)
- 26. 将 28、25、26、42、47、30、45、29、5 插入最初为空的二叉查找树中。画出最终的二叉查找树。(6, 7)
- 27. 证明带有 n 个节点的二叉树恰好有 n + 1 个空子树 (nullptr)。(1, 2)
- 28. 假设给定两个元素序列，分别对应中序序列和先序序列。证明可以重建唯一的二叉树。(1, 3)
- 29. 下面列出了二叉树节点的两种不同顺序：
  - 先序：ABCDEFGHIJKLM
  - 中序：CEDFBHAJIKGML
  - 画出二叉树。(1, 3)
