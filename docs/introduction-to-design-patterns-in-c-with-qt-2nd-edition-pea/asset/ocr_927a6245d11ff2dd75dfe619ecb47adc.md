![](bbox=[0.08, 0.12, 0.15, 0.18])

# ## What Is a Ui Class?

A Ui class is a class that contains only auto-generated code produced by the uic tool. It can be used as a base class or as a data member of the custom form. Its members are initialized from the setupUi() method.

![](bbox=[0.08, 0.24, 0.15, 0.27])

# ### NOTE

Designer initially connects a couple of signals from the QDialogButtonBox to the QDialog accept() and reject() slots. You can see this from the Signals and Slots Editor dockable. What this means is that as long as the underlying Product object is not changed until OK is pressed, the reject() base class behavior closes the dialog, as you probably won't. You still might want to override accept(), but you do not need to connect a button's signal to it. The base class version also closes the dialog.

# ## Approaches to Integration

Following are three approaches to integration of a Ui class with a custom QWidget-based form class.

+   1. Aggregation as a pointer member
+   2. Multiple (private) Inheritance
+   3. Aggregation as an embedded object

Aggregation by pointer is the recommended (and default) approach because it makes it possible to change the Ui file without causing binary breakage with the ProductForm header file. Example 9.11 shows aggregation by pointer member. ProductForm.h uses a forward class declaration instead of including the Ui_ProductForm.h directly.

# ### EXAMPLE 9.11 src/designer/delegation/productform.h

```
```cpp
[ . . . ]
#include <QDialog>
class Product;
class Ui_ProductForm;
class QWidget;
class QAbstractButton;
class ProductForm : public QDialog {
Q_OBJECT
public:
```
```