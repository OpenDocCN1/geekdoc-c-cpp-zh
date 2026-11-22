
```java
class GraphSearch
{
    public myNode rNode;
    public ArrayList nodeList = new ArrayList();
    public int[][] adjacencyMatrix; // Creating the Adjacency Matrix
    int sizeList;

    public void assignRootNode(myNode n)
    {
        this.rNode = n;
    }

    public void appendNode(myNode n)
    {
        nodeList.add(n);
    }

    // This method will be called to make connect two nodes
    public void joinNode(myNode startNode, myNode endNode)
    {
        if (adjacencyMatrix == null)
        {
            sizeList = nodeList.size();
            adjacencyMatrix = new int[sizeList][sizeList];
        }

        int sIndex = nodeList.indexOf(startNode);
        int eIndex = nodeList.indexOf(endNode);
        adjacencyMatrix[sIndex][eIndex] = 1;
        adjacencyMatrix[eIndex][sIndex] = 1;
    }

    private myNode ChildNodeStatus(myNode node)
    {
        int idNo = nodeList.indexOf(node);
        int idNo2 = 0;
        while (idNo2 < sizeList)
        {
            if (adjacencyMatrix[idNo][idNo2] == 1 &&
                ((myNode) nodeList.get(idNo2)).isVisited == false)
            {
                return (myNode) nodeList.get(idNo2);
            }
            idNo2++;
        }
        return null;
    }

    // Traversing Graph using BFS
    public void BreadthFirstSearch()
    {
        Queue myQue = new LinkedList();
        myQue.add(this.rNode);
        displayNode(this.rNode);
        rNode.isVisited = true;
        while (!myQue.isEmpty())
        {
            myNode n = (myNode) myQue.remove();
            myNode child;
            while ((child = ChildNodeStatus(n)) != null)
            {
                child.isVisited = true;
                displayNode(child);
                myQue.add(child);
            }
        }
        removeNodes();
    }

    // Traversing Graph using DFS
    public void DepthFirstSearch()
    {
        Stack myStack = new Stack();
        myStack.push(this.rNode);
        this.rNode.isVisited = true;
        displayNode(this.rNode);
        while (!myStack.isEmpty())
        {
            myNode n = (myNode) myStack.peek();
            myNode child = ChildNodeStatus(n);
            if (child != null)
            {
                child.isVisited = true;
                displayNode(child);
                myStack.push(child);
            }
            else
                myStack.pop();
        }
        removeNodes();
    }

    // Utility methods for clearing Isvisited property of node
    private void removeNodes()
    {
        int count = 0;
        while (count < sizeList)
        {
            myNode mynode = (myNode) nodeList.get(count);
            mynode.isVisited = false;
            count++;
        }
    }

    // Utility methods for printing the node's label
    public void displayNode(myNode nodeDisplay)
    {
        System.out.print(nodeDisplay.caption + " ");
    }
}
```

## Index

### A

- Abstraction, 5, 35
- Access Specifier, 7, 288, 299
- Adapter, 310, 315, 316, 319, 322, 324, 326, 329, 331, 333
- API, 284, 307, 310
- Applet, 3, 210, 309, 334, 335, 336, 337, 338, 339, 340, 341, 342, 343, 344, 345, 349, 350, 351, 352, 353, 356
- Application Programming Interface, 284, 307
- Arithmetic Assignment Operator, 56, 235, 239, 271
- Array, 47, 48, 69, 71, 78, 89, 155, 160, 171, 211, 212, 213, 214, 215, 216, 217, 218, 219, 220, 221, 222, 227, 260, 292, 293, 355
- Arrays, 47, 48, 160, 211
- ASCII, 39
- AWT, 307, 308, 309, 310, 317, 340, 342
- AWT Frames, 310

### B

- Bitwise Logical Operator, 248
- Boolean, 37, 41, 159, 196, 203, 207, 208, 225, 233, 235, 242, 243, 271
- Boolean Datatype, 199
- Boolean Literals, 203, 207
- Boolean Logical Operators, 242
- Bytecode, 196, 224

### C

- Call by Reference, 78, 86, 88
- Call by Value, 78, 86, 87
- Character Datatype, 39, 198, 199
- Character Literals, 203, 209
- Character User Interface, 210
- Class Variables, 200, 201
- constructor parameter, 105
- Constructors, 96, 97, 98, 100, 102, 107, 126, 154, 311, 317, 320, 321, 322, 328, 330, 332, 354
- Container, 307, 308, 309, 310, 335
- Control Statements, 233, 237, 239, 241, 243, 245, 247, 249, 251, 253, 255, 257, 259, 261, 263, 265, 267, 269, 271, 273, 275, 277, 279, 281
- Copy constructor, 98

### D

- Datatypes, 36, 37, 40, 47, 196, 197, 199
- de-referencing operator, 137
- Decimal Literals, 204
- Default Argument, 78, 85, 86, 101
- Default constructor, 25, 98, 99, 100, 101, 102, 108, 109, 110
- Destructors, 96, 97, 108, 109, 153, 154
- Dynamic Binding, 6
- Dynamic binding, 2, 136
- Dynamic constructor, 98
- Dynamic polymorphism, 136

### E

- Encapsulation, 2, 4, 35
- endl Manipulator, 147

### F

- Floating-Point Datatypes, 197
- Floating-Point Literals, 203, 206
- Formatting Operations, 143
- Frame window, 310, 313, 315, 316
- Friend Functions, 76, 112
- Function, 54, 69, 71, 74, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 89, 90, 91, 93, 94, 95, 96, 112, 114, 139, 141, 142, 143, 157
- Function Overloading, 94
- Function Prototype, 78, 80
- function signature, 94, 157, 160

### G

- Global Constructor, 111
- global variables, 64, 66, 111, 156, 160, 179
- Graphical User Interface, 210, 307, 334
- Graphics, 307, 309, 337, 341, 342, 344, 345, 346, 347, 348, 349, 350, 351, 352, 353, 356
- GUI, 210, 307, 308, 309, 311, 313, 315, 317, 319, 321, 323, 325, 327, 329, 331, 333, 334, 335, 337, 339, 341, 343, 345, 347, 349, 351, 353, 355

### H

- Hexadecimal Literals, 205
- Hierarchical inheritance, 14, 23, 120
- HTML, 210, 222, 307, 335, 336, 337, 338, 339
- HTML Applet Tag, 338
- Hybrid inheritance, 120, 132

### I

- I/O Flags, 143, 145, 146
- Identifier, 42, 48, 153, 199
- Implements keyword, 291, 292
- implicit call, 98
- infinite loop, 257, 263, 264
- Inheritance, 2, 5, 12, 13, 14, 15, 16, 17, 18, 19, 20, 23, 35, 116, 118, 120, 121, 122, 123, 124, 125, 126, 127, 128, 130, 132, 133, 153
- initializer, 259
- Inline constructor, 98
- Inline Function, 79, 93
- Instance Variables, 200
- instanceof operator, 249, 272
- Integer Datatypes, 196
- Integer Literals, 203
- Interface, 210, 283, 284, 285, 287, 289, 291, 292, 293, 294, 295, 297, 299, 300, 301, 303, 304, 305, 307, 334, 348
- Iteration statements, 251, 257, 261, 263

### J

- Java Applets, 210
- Java Applications, 210
- Jump Statements, 263
- junk characters, 97

### L

- Labels, 317, 320
- Late Binding, 139, 141
- Left Shift Operator, 63, 247
- Listener, 310, 313, 314, 315, 316, 317, 318, 319, 321, 322, 323, 324, 325, 326, 327, 328, 329, 331, 333
- Literals, 203, 204, 205, 206, 207, 209, 210
- Local Variables, 200, 202

### M

- Message Passing, 6, 35
- Multilevel inheritance, 14, 120
- Multiple inheritance, 14, 20, 21, 23, 120
- multiple inheritance, 1, 20, 21, 23, 35, 116, 124, 125, 126, 128, 130, 190, 291, 294, 297
- Multithreading, 338, 343

### N

- Nested loop, 257

### O

- Octal Literals, 204
- One-Dimensional Array, 211, 212, 213, 214
- OOP, 1, 2, 3, 5, 6, 7, 9, 11, 13, 14, 15, 17, 19, 20, 21, 22, 23, 25, 27, 29, 31, 33, 34, 35, 42, 153, 195
- Operand, 62
- Operator Precedence, 68, 69, 70, 71, 250, 251
- Operators, 51, 52, 53, 54, 55, 56, 57, 58, 60, 62, 64, 67, 71, 75, 76, 110, 138, 155, 156, 160, 235, 236, 237, 239, 241, 242, 243, 245, 246, 247, 248, 249, 251, 253, 255, 257, 259, 261, 263, 265, 267, 269, 271, 273, 275, 277, 279, 281

### P

- Package, 10, 283, 284, 285, 286, 287, 288, 289, 290, 291, 293, 295, 297, 298, 299, 301, 303, 305, 306, 307, 308
- Parameterized constructor, 25, 98, 100, 101, 102, 110, 128, 129
- Pointers, 47, 48, 153, 160
- Polymorphism, 2, 5, 6, 35, 136
- postfix notations, 244, 271

### R

- Recursion, 78, 92
- recursion error, 92
- Reference Variables, 50, 293
- Relational Operators, 57, 241, 242
- Right Shift Operator, 62, 247

### S

- Schedule feasibility, 115
- Selection Statements, 251
- Single inheritance, 14, 120
- specified listener, 317, 321
- standalone application, 210, 353
- static polymorphism, 136
- String Literals, 203
- structures, 43, 44, 65, 73
- subinterface, 294
- Superclass, 15, 29, 30, 288
- superinterfaces, 294

### T

- Text Fields, 320

### U

- Unicode, 39, 198, 209, 225
- URL, 334, 336, 338

### V

- Variables, 36, 48, 50, 51, 155, 199, 200, 201, 202, 293, 295, 297
- virtual function, 35, 136, 139, 141, 142, 143, 192, 193

### W

- Web browser, 210, 211, 334, 335, 336, 338, 339, 340, 343
- Web server, 196
- Window, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 318, 319, 322, 324, 325, 326, 327, 328, 329, 330, 331, 332, 333, 339, 340
