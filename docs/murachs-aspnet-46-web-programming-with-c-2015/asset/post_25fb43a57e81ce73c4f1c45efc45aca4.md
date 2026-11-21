
## How to add AutoPostBack functionality with jQuery

### In your Javascript file

```javascript
$(document).ready(function () {
    $('.autoPostBack').change(function () {
        $(this).closest('form').submit();
    });
});
```

### In your view

```html
<select id="ddlProducts" name="ddlProducts" class="autoPostBack">
```

## Working with the FormCollection object in the Order controller

```csharp
namespace Ch25Cart.Controllers {
    public class OrderController : Controller
    {
        [HttpGet]
        public ActionResult Index(string id) {
            OrderModel orderData = new OrderModel();
            // get list for drop-down from temp data or model
            SelectList products = (SelectList)TempData["products"];
            if (products == null) {
                var list = orderData.GetProductsList();
                products = new SelectList(
                    list, "ProductId", "Name", id);
            }
            // if no URL parameter, get first product and reload page
            if (string.IsNullOrEmpty(id)) {
                id = products.ElementAt(0).Value;
                TempData["products"] = products;
                return RedirectToAction("Index", "Order", new { id });
            }
            else { // get selected product and pass it to the view
                OrderViewModel order = new OrderViewModel();
                orderData.LoadOrder(order, id);
                order.ProductsList = products;
                return View(order);
            }
        }
        [HttpPost] // post back - get selected ddl value and reload page
        public RedirectToRouteResult Index(FormCollection form)
        {
            string pID = form["ddlProducts"];
            return RedirectToAction("Index", "Order", new { id = pID });
        }
    }
}
```

## Description

- The FormCollection object is a name/value collection object. It contains the string values of the elements of a form that has been posted to the server. To be in the FormCollection object, an element must have a name attribute.

## How to work with model binding

In the last figure, you learned how to work with data posted to the server by retrieving it from the FormCollection object. But there are two problems with that approach. First, you have to remember the names of the controls in the view and manually type the names in the controller. This requires switching between the two files and can also introduce errors. Second, it means your controller needs to know details about your view, which makes them more tightly coupled than you want.

The solution to these problems is to use model binding. You can think of model binding as making your controller’s POST action method strongly-typed. Here’s how to set it up.

First, in your view, you bind the controls to the model using Html For helpers. For instance, figure 25-15 shows the Quantity text box and the ProductID hidden field of the Order/Index view, rewritten to use the Html.TextBoxFor and Html.HiddenFor helpers.

Unfortunately, the syntax for a For helper can be hard to follow because the first parameter is a Lambda expression. In the Lambda expressions in this example, “m” represents the view’s Model property. So, the expression is telling the helper which property of the model to bind to. This means that the Html.TextBoxFor helper is binding the textbox to the Quantity property of the Model’s SelectedProduct property, and the Html.HiddenFor helper is binding the hidden field to the ProductID property of the SelectedProduct property.

Then, in the POST action method in the controller, you change the object passed to the method from the FormCollection object to the type of the view’s Model property. In this example, the Cart controller uses the POST List action method to accept an OrderViewModel object rather than a FormCollection object.

Making these two adjustments means that when your form posts to the server, the action method is passed a strongly-typed object, and you can use IntelliSense to work with the data sent from the form.

Once again, it’s worth taking the time to look at the rest of the Cart controller. Here, the POST List action method receives data posted from the form, uses it to add a product to the cart, and then implements the PRG pattern by redirecting to the GET List action method. But first, it stores the cart in the TempData object.

The GET List action method first checks the TempData object for a CartViewModel object called cart. If it isn’t there, it uses the Cart model to retrieve the cart view model object. Then, it sends the cart view model to the view.

There is also a GET Index action method that does nothing but redirect to the GET List action method. This is because the main GET action method for this controller is called List instead of Index. Although this name was chosen to make the URL more descriptive (Cart/List), if users navigate to just Cart/, they will get 404 File Not Found errors. However, adding an Index action method that redirects to List fixes this problem.

## The Quantity textbox and ProductID hidden field of the Order/Index view, after it has been revised for model binding

```razor
@Html.TextBoxFor(m => m.SelectedProduct.Quantity,
new { id = "txtQuantity" , @class = "form-control" })
@Html.HiddenFor(m => m.SelectedProduct.ProductID)
```

## Working with model binding in the Cart controller

```csharp
namespace Ch25Cart.Controllers {
    public class CartController : Controller
    {
        private CartModel cartData = new CartModel();

        [HttpGet]
        public RedirectToRouteResult Index() {
            return RedirectToAction("List/");
        }

        [HttpGet]
        public ViewResult List()
        {
            CartViewModel cart = (CartViewModel)TempData["cart"];
            if (cart == null) cart = cartData.GetCart();
            return View(cart);
        }

        [HttpPost]
        public RedirectToRouteResult List(OrderViewModel order)
        {
            cartData.AddToCart(order);
            TempData["cart"] = cartData.GetCart();
            return RedirectToAction("List", "Cart");
        }
    }
}
```

## Description

- When working with the FormCollection object, you need to remember the names of the view’s controls. This can lead to typos and other errors.
- Model binding lets you post the view model of a strongly-typed view directly to the controller and then work with the view model instead.
- Model binding provides IntelliSense support when working with data posted from the view, and it also keeps your controller from having to know anything about how your view is constructed.
- The easiest way to set up model binding is to use the Html For helpers in your view. In the example above, the Html.TextBoxFor and Html.HiddenFor helpers replace the last two examples shown in figure 24-12.
- Both the textbox and the hidden field will have the name attributes generated by the HTML helpers. You can view the page source code in the browser to see the HTML produced by these helpers.

## Perspective

Now that you’ve completed this chapter, you can start to appreciate the striking differences between Web Forms and MVC development. If you experiment with the downloadable application for this chapter, you will get an even better idea of how MVC works. Then, you can decide whether you want to learn more about MVC and maybe use it for your own applications.

## Terms

- MVC (Model-View-Controller) design pattern
- model
- view
- controller
- view model
- bundling framework
- ASP.NET MVC
- view engine
- inline data binding
- Razor view engine
- routing framework
- action method
- layout view
- strongly-typed view
- HTML helper
- PRG (Post-Redirect-Get) pattern
- model binding

## Summary

- The *MVC (Model-View-Controller) design pattern* provides a modular structure that makes applications easier to test and maintain.
- The *model* handles data, the *view* handles the user interface, and the *controller* handles HTTP requests and coordinates the model and the view. The optional *view model* transfers data from the controller to the view and is widely used in ASP.NET MVC applications.
- ASP.NET MVC uses the *Razor view engine* to add dynamic data to the static HTML in a view, and it uses a *routing framework* to direct HTTP requests to the correct controller.
- The files in the Models and Controllers folders are regular class files. The model files handle data, including applying business and validation rules. The controller files handle HTTP requests by using *action methods*. The goal is to have “fat” models and “skinny” controllers.
- The files in the Views folder produce the HTML for the pages. These files should have the same name as their associated action method, should be in a folder with the same name as their associated controller, and can be *strongly-typed*. The *layout view* functions as a master page for other views.
- *HTML helpers* are used to add controls to a view. Controls must have a name attribute and be in a form element. You can work with data posted to the server through the FormCollection object or with *model binding*.
- ASP.NET MVC applications commonly implement the *PRG (Post-Redirect-Get) pattern* when handling postbacks.
