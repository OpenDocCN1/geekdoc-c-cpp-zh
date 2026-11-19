# EXAMPLE 2.24 src/early-examples/thing/thing.h

```
#ifndef THING_H_
#define THING_H_

class Thing {
public:
	void set(int num, char c);
	void increment();
	void show();

private:
	int m_Number;
	char m_Character;
};
#endif
```

# EXAMPLE 2.25 src/early-examples/thing/thing.cpp

```
#include <QTextStream>
#include "thing.h"

void Thing::set(int num, char c) {
	m_Number = num;
	m_Character = c;
}

void Thing::increment() {
	++m_Number;
	++m_Character;
}

void Thing::show() {
	QTextStream cout (stdout);
	cout << m_Number << '\t' << m_Character << endl;
}
```