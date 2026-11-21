+   2. If you are using Visual Studio 2010 Professional or Enterprise, on the **File** menu, point to **New**, and then click **Web Site**.

+   3. If you are using Visual Web Developer 2010 Express, on the **File** menu, click **New Web Site**.

+   4. In the **New Web Site** dialog box, click the **WCF Service** template. Select **File System** in the **Location** drop-down list box, and specify the `\\Microsoft Press\\Visual CSharp Step By Step\\Chapter 29\\ProductDetailsService` folder under your **Documents** folder and then click **OK**.

+   5. click the `C:\\...\\ProductDetailsService\\` project. In the **Properties** window, set the **Use dynamic ports** property to **False** and set the **Port number** property to **4600**.

> **Note** It is important to specify a different port from the ProductInformationService Web service; otherwise, the two Web services will conflict.

+   6. On the **Website** menu, click **Add Reference**. In the **Add Reference** dialog box, click the **Browse** tab. In the toolbar, click the **Up One Level** button, browse to the folder **ProductDetails.Contracts\\ProductDetails.Contracts\\bin\\Debug** folder, select the **ProductDetailsContracts.dll** assembly, and then click **OK**.

+   7. In **Solution Explorer**, expand the **App_Code** folder if it is not already open, right-click the **file Service.cs**, and then click **Rename**. Change the name of the file to **ProductDetails.cs**.

+   8. In the **App_Code** folder, delete the file **IService.cs**. This file is not needed by the Web service.

+   9. Double-click the **ProductDetails.cs** file to display it in the **Code and Text Editor** window.

+   10. Add the following **using** statements to the list at the top of the file:

```
using System.Data.Linq;
using System.Data.SqlClient;
using ProductDetails.Contracts;
```

+   11. Modify the definition of the **Service** class, change the name to **ProductDetails**, and specify that it implements the **IProductDetails** interface, as shown next in bold. Remove the **GetData** and **GetDataUsingDataContract** methods from the **ProductDetails** class:

```
public class ProductDetails : IProductDetails
{
}
```

+   12. Add the **GetProduct** method shown next in bold to the **ProductDetails** class:

```
public class ProductDetails : IProductDetails
{
    public Product GetProduct(string productID)
```