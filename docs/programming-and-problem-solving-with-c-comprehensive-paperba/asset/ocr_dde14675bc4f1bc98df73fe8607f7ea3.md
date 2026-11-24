12. What's wrong with the following class declarations?

```
class BaseClass
{
public:
	virtual void BaseAlpha();
private:
	float baseField;
};
```

```
class DerivedClass : public BaseClass
{
public:
	virtual void BaseAlpha();
private:
	int derivedField;
};
```

13. Explain the difference between an is-a relationship and a has-a relationship.

14. When we code a derived class in separate files, which of the following steps do we take?

+   a. Include the base class specification and implementation file in both the derived class specification file and its implementation files.
+   b. Include the base class specification file in the derived class specification file, and include the base class implementation file in the derived class implementation file.
+   c. Include the base class specification file in the derived class specification file.
+   d. Include the base class implementation file in the derived class implementation file.

15. What is the task of the brainstorming phase?

16. What is the task of the filtering phase?

17. What is the task of the scenario exploration phase?

18. What is the task of the responsibility algorithm phase?

19. At which phase is a concrete data representation chosen?

# Programming Warm-Up Exercises

1. Given the following declaration for a TestScore class, write a derived class declaration called IDScore that adds an integer student ID number as a private member, and that supplies (1) a constructor whose parameters correspond to the three member fields, and (2) an observer that returns the ID number.

```
class TestScore
{
public:
	TestScore(string name, int score);
	string GetName() const;
	int GetScore() const;
private:
	string studentName;
	int studentScore;
};
```