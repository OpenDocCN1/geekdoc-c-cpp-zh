# EXAMPLE 6.44 src/quizzes/virtual-quiz.cpp

```
class Shape {
public:
    virtual void draw(Position p);
    virtual void draw(PaintEngine* pe, Position p);
};

class Square : public Shape {
public:
    void draw(Position p);
private:
    void draw(int x, int y);
};

int main() {
    Position p(4,3);
    Position q(5,6);
    PaintEngine* pe = ...;
    Square sq;

    sq.draw(p);        1
    sq.draw(pe, p);    2
    sq.draw(3,3);      3

    Shape* sp = &sq;   4
    sp->draw(pe, q);   5
    sp->draw(3,2);     6
}
```

+   1 _______
+   2 _______
+   3 _______
+   4 _______
+   5 _______
+   6 _______