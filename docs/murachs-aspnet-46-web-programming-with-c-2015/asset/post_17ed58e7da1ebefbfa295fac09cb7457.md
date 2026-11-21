
## The Default.aspx.cs file

```
public partial class Default : System.Web.UI.Page
{
    protected void Control_CallingDataMethods(
        object sender, CallingDataMethodsEventArgs e)
    {
        e.DataMethodsObject =
            new Ch18ProductMaintenance.Models.ProductDB();
    }

    protected void dvProduct_ItemDeleted(
        object sender, DetailsViewDeletedEventArgs e)
    {
        grdProducts.DataBind();
    }

    protected void dvProduct_ItemInserted(
        object sender, DetailsViewInsertedEventArgs e)
    {
        grdProducts.DataBind();
    }

    protected void dvProduct_ItemUpdated(
        object sender, DetailsViewUpdatedEventArgs e)
    {
        grdProducts.DataBind();
    }

    protected void grdProducts_PreRender(object sender, EventArgs e)
    {
        grdProducts.HeaderRow.TableSection = TableRowSection.TableHeader;
    }
}

## The ProductDB class

Figure 18-22 presents the ProductDB data access class that's used by this application. This class starts with the using directives that are needed to handle concurrency and data validation errors. Note that there's no using directive for the Models folder. That's because this file is in the Models folder, so it can access other classes in that folder without having to use fully-qualified names.

The ProductDB class has a private variable named db that stores a HalloweenEntities object context. This object context is instantiated in the constructor for the class. Then, this object is used by the six public methods in this class that provide for select, update, delete, and insert operations.

This class includes three select methods. The one named GetProducts is used to get the products that are displayed in the GridView control. Because this method returns an IQueryable object, it can implement paging and sorting as shown in figure 18-10.

The GetProduct method is used to get the product that's displayed in the DetailsView control. The product that's retrieved is determined by the product that's selected in the GridView control. This method starts by checking if the value that's passed from the GridView control is null, which happens the first time the page is loaded. Then, the method returns the first product after the products are ordered by name. Since the products in the GridView control are ordered by name by default, that means that the data for the first product in the GridView control is displayed.

If the value that's passed by the GridView control isn't null, the GetProduct method continues by calling the private GetProductById method. This method simply returns the product with the specified ID.

The GetCategories method returns the categories ordered by long name. These categories are displayed in the drop-down lists in the EditItem and InsertItem templates of the DetailsView control to make it easy for the user to select a category.

The InsertProduct method inserts a product into the Products table with the data the user enters in the DetailsView control. It accepts a ModelMethodContext object from the DetailsView control. Then, it uses this object to add a new product with the values from the DetailsView control to the model object and to check if any errors occurred during that operation. If no errors occurred, it then adds the product to the collection of objects in the object context and updates the database.

If a validation exception is thrown when the database is updated, a private method named HandleValidationError is called. If any other exception is thrown, a private method named HandleError is called. The signatures for these methods are shown at the end of this class. Note that the ModelMethodContext object is passed to both of these methods. That way, the methods can add an appropriate error message to the page's ModelStateDictionary object.

## The ProductDB.cs file in the Models folder

```
...
using System.Web.UI.WebControls;
using System.Data.Entity.Infrastructure;
using System.Data.Entity.Validation;

public class ProductDB
{
    HalloweenEntities db;
    public ProductDB()
    {
        db = new HalloweenEntities();
    }

    public IQueryable<Product> GetProducts()
    {
        return from p in db.Products
               orderby p.Name
               select p;
    }

    public Product GetProduct([Control] string grdProducts)
    {
        if (grdProducts == null)
            return (from p in db.Products
                    orderby p.Name
                    select p).FirstOrDefault();
        else
            return GetProductById(grdProducts);
    }

    private Product GetProductById(string id)
    {
        return (from p in db.Products
                where p.ProductID == id
                select p).FirstOrDefault();
    }

    public IQueryable<Category> GetCategories()
    {
        return from c in db.Categories
               orderby c.LongName
               select c;
    }

    public void InsertProduct(ModelMethodContext cxt)
    {
        var item = new Product();
        cxt.TryUpdateModel(item);
        if (cxt.ModelState.IsValid)
        {
            db.Products.Add(item);
            try {
                db.SaveChanges();
            }
            catch (DbEntityValidationException ex) {
                HandleValidationError(ex, cxt);
            }
            catch (Exception ex) {
                HandleError(ex, cxt);
            }
        }
    }
}

The UpdateProduct method updates the selected product with the data the user enters in the DetailsView control. It accepts two parameters: a string that contains the product ID and a ModelMethodContext object. Both of these values are passed from the DetailsView control. Notice that the ProductID parameter has the same name and data type as the column that's identified by the DataKeyNames property of the control.

The update method uses the GetProductById method to retrieve the product to be updated. This is the same method that's used by the GetProduct method to get the product that's displayed in the DetailsView control. If this product isn't found, an error is added to the ModelStateDictionary object and the method ends. Otherwise, the TryUpdateModel method is used to update the model object with the data in the DetailsView control. If no errors occur, the updated product is saved to the database.

Like the insert method, the update method catches any exceptions that are thrown when the database is updated. That includes concurrency exceptions as well as validation exceptions and other exceptions. If a concurrency exception is thrown, a private method named HandleConcurrencyError is called. Notice that in addition to the Exception object and the ModelMethodContext object, this method accepts a Boolean value that indicates if a product is being updated or deleted. That way, a different message can be displayed for update and delete operations.

The DeleteProduct method deletes the product that's selected in the GridView control and displayed in the DetailsView control. It accepts a product ID and a ModelMethodContext object from the DetailsView control just like the update method. It also uses the GetProductById method to get the product to be deleted. If that product is found, it's marked for deletion and then deleted from the database.

Notice that nothing happens if the product isn't found. To understand why, you need to remember that an application ends after it generates a web page. Because of that, the object context is null when the user clicks the Delete button. Then, if the product isn't found in the database, nothing needs to be done because the product doesn't exist in the object context. If you wanted to, though, you could notify the user that the product has already been deleted, but that isn't usually necessary.

Also notice that this code catches concurrency exceptions. A concurrency exception can occur if the product is deleted by another user between the time it's retrieved at the beginning of the DeleteProduct method and the time the database is updated. Although that's unlikely to happen, you should still provide for this possibility.
