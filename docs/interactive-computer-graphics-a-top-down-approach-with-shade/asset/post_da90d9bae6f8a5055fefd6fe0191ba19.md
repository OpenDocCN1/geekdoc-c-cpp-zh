
as we can go, then go back up to the first right branch, and proceed recursively. This order of traversal is called a **pre-order traversal**.

We can write a tree-traversal function in one of two ways. We can do the traversal explicitly in the application code, using stacks to store the required matrices and attributes as we move through the tree. We can also do the traversal recursively. In this second approach, the code is simpler because the storage of matrices and attributes is done implicitly. We develop both approaches because both are useful and because their development yields further insights into how we can build graphics systems.

## 8.4.1 A Stack-Based Traversal

Consider the drawing of the figure by a function `figure`. This function might be called from the display callback or from a mouse callback in an animation that uses the mouse to control the joint angles. The model-view matrix, **M**, in effect when this function is invoked, determines the position of the figure relative to the rest of the scene (and to the camera). The first node that we encounter results in the torso being drawn with **M** applied to all the torso’s primitives. We then trace the leftmost branch of the tree to the node for the head. Here we invoke the function head with the model-view matrix updated to **MM**<sub>h</sub>. Next, we back up to the torso node, then go down the subtree defining the left arm. This part looks just like the code for the robot arm; we draw the left-upper arm with the matrix **MM**<sub>lu_a</sub> and the left-lower arm with matrix **MM**<sub>lu_a</sub>**MM**<sub>ll_a</sub>. Then we move on to the right arm, left leg, and right leg. Each time we switch limbs, we must back up to the root and recover **M**.

It is probably easiest to think in terms of the current transformation matrix of Chapter 3—the model-view matrix C that is applied to the primitives defined at a node. The matrix C starts out as **M**, is updated to **MM**<sub>h</sub> for the head, and later to **MM**<sub>lu_a</sub>**MM**<sub>ll_a</sub>, and so on. The application program must manipulate C before each call to a function defining a part of the figure. Note that as we back up the tree to start the right upper arm, we need **M** again. Rather than reforming it (or any other matrix we might need to reuse in a more complex model), we can store (push) it on a stack and recover it with pop. Here is a simple stack class with a capacity of 50 matrices:

```
class matrix_stack
{
public:
    static const int MAX = 50;
    matrix_stack() { index = 0; }
    void push(const mat4& matrix);
    mat4 pop();
private:
    mat4 matrices[MAX];
    int index;
};
```

```
void matrix_stack::push(const mat4& matrix)
{
    matrices[index] = matrix;
    index++;
}

mat4 matrix_stack::pop()
{
    index--;
    return matrices[index];
}
```

Our traversal code will have translations and rotations intermixed with pushes and pops of the model-view matrix. Consider the code (without parameter values) for the beginning of the function figure:

```
mat4 model_view;
matrix_stack mvstack;
figure()
{
    mvstack.push(model_view);
    torso();
    model_view = model_view*Translate()*Rotate();
    head();

    model_view = mvstack.pop();
    mvstack.push(model_view);
    model_view = model_view*Translate()*Rotate();
    left_upper_arm();

    model_view = mvstack.pop();
    mvstack.push(model_view);
    model_view = Translate()*Rotate();
    left_lower_arm();

    model_view = mvstack.pop();
    mvstack.push(model_view);
    model_view = Translate()*Rotate();
    right_upper_arm();

    model_view = mvstack.pop();
    mvstack.push(model_view);
    ...
}
```

The first push duplicates the current model-view matrix putting the copy on the top of the model-view-matrix stack. This method of pushing allows us to work immediately with the other transformations that alter the model-view matrix, knowing that we have preserved a copy on the stack. The following calls to Translate and Rotate determine Mh and concatenate it with the initial model-view matrix. We can then generate the primitives for the head. The subsequent pop recovers the original model-view matrix. Note that we must do another push to leave a copy of the original model-view matrix that we can recover when we come back to draw the right leg.

The functions for the individual parts are similar to the previous example. Here is the torso function:

```
void torso()
{
    mvstack.push(model_view);
    instance = Translate(0.0, 0.5*TORSO_HEIGHT, 0.0)
        *Scale(TORSO_WIDTH, TORSO_HEIGHT, TORSO_WIDTH);
    glUniformMatrix4fv(model_view_loc, 16, GL_TRUE, model_view*instance);
    colorcube();
    glDrawArrays(GL_TRIANGLES, 0, N);
    model_view = mvstack.pop();
}
```

Note the use of a push at the beginning and a pop at the end of the function. These serve to isolate the code and protect other parts of the program from being affected by state changes in this function. You should be able to complete this function by continuing in a similar manner.

Appendix A contains a complete program that implements this figure with a menu that will allow you to change the various joint angles. The individual parts are implemented using parallelepipeds, and the entire model can be shaded as we discussed in Chapter 5.

We have not considered how attributes such as color and material properties are handled by our traversal of a hierarchical model. Attributes are state variables: Once set, they remain in place until changed again. Hence, we must be careful as we traverse our tree. For example, suppose that within the code for torso we set the color to red and then within the code for head set the color to blue. If there are no other color changes, the color will still be blue as we traverse the rest of the tree and may remain blue after we leave the code for figure. Here is an example in which the particular traversal algorithm can make a difference, because the current state can be affected differently depending on the order in which the nodes are visited.

This situation may be disconcerting, but there is a solution. We can create other stacks that allow us to deal with attributes in a manner similar to our use of the model-view matrix. If we push the attributes on the attribute stack on entry to the function figure, and pop on exit, we have restored the attributes to their original state. Moreover, we can use additional pushes and pops within figure to control how attributes are handled in greater detail.

In a more complex model, we can apply these ideas recursively. If, for example, we want to use a more detailed model of the head—one incorporating eyes, ears, a nose, and a mouth—then we could model these parts separately. The head would then itself be modeled hierarchically, and its code would include the pushing and popping of matrices and attributes.

Although we have discussed only trees, if two or more nodes call the same function, we really have a DAG, but DAGs present no additional difficulties. Color Plates 22 and 27 show hierarchical models of robots and figures used in simulations. These objects were created with high-level interactive software that relies on our ability to traverse hierarchical structures to render the models.

The approach that we used to describe hierarchical objects is workable but has limitations. The code is explicit and relies on the application programmer to push and pop the required matrices and attributes. In reality, we implemented a stack-based representation of a tree. The code was hardwired for the particular example and thus would be difficult to extend or use dynamically. The code also does not make a clear distinction between building a model and rendering it. Although many application programmers write code in this form, we prefer to use it primarily to illustrate the flow of an OpenGL program that implements tree hierarchies. We now turn to a more general and powerful approach to working with tree-structured hierarchies.

# 8.5 USE OF TREE DATA STRUCTURES

Our second approach is to use a standard tree data structure to represent our hierarchy and then to render it with a traversal algorithm that is independent of the model. We use a left-child, right-sibling structure.

Consider the alternate representation of a tree in Figure 8.15. It is arranged such that all the elements at the same level are linked left to right. The children of a given node are represented as a second list arranged from the leftmost child the rightmost. This second list points downward in Figure 8.15. This representation describes the structure of our hierarchical figure, but the structure still lacks the graphical information.

At each node, we must store the information necessary to draw the object: a function that defines the object and the homogeneous coordinate matrix that positions the object relative to its parent. Consider the following node structure:

```
typedef struct treenode
{
    mat m;
    void (*f)();
    struct treenode *sibling;
    struct treenode *child;
} treenode;
```

![](img/35e619ad054ed9864569136343c33f02_468_0.png)

FIGURE 8.15 (a) Tree. (b) Left-child, right-sibling representation.
