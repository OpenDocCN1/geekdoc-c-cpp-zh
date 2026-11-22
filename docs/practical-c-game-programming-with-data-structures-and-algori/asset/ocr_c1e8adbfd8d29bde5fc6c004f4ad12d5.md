Next, we can define the subclasses, starting with the composite class and its child classes, Sequence and Selector, as shown in Figure 9.4. Following that, we can implement the task classes, as shown in the following class diagram:

![](bbox=[0.13, 0.16, 0.87, 0.46])

# Figure 9.4 – BT nodes class diagram

For the declarations of the TreeNode subclasses, refer to the following C++ code:

```
class CompositeNode : public TreeNode
{
protected:
    vector<std::shared_ptr<TreeNode>> _children;
public:
    void AddChild(shared_ptr<TreeNode> childNode);
};
class Sequence : public CompositeNode
{
public:
    ETreeStatus Update(float DeltaTime) override;
};
class Selector : public CompositeNode
{
public:
    ETreeStatus Update(float DeltaTime) override;
};
```