# The Models folder of the Shopping Cart application

![](bbox=[0.15, 0.1, 0.4, 0.31])

# How to add a model

+   - Right-click the Models folder and select Add→Class to display the Add New Item dialog box. Then, enter a name and click Add.

# The Cart model

```
namespace Ch25Cart.Models {
    public class CartModel {
        public CartViewModel GetCart() {...}
        public void AddToCart(OrderViewModel order) {...}

        //Data Access method
        private List<ProductViewModel> GetCartFromDataStore() {...}
    }
}
```

# The Cart view model

```
namespace Ch25Cart.Models {
    public class CartViewModel {
        public List<ProductViewModel> CartItems { get; set; }
    }
}
```

# Description

+   - The model contains the code that deals with data.
+   - A model is composed of regular class files. Generally, you’ll follow some kind of naming convention for these files, as shown above, but this isn’t required.
+   - You can use as many class files in your model as you need, and you can divide your model into smaller sections, such as sections for data access code and view models.
+   - View models aren’t required, but if you use them, they should contain only what is needed by the view.