
## The code for the Product Maintenance form

Figure 14-13 shows the code for this version of the Product Maintenance form. The first thing you should notice here is the code for the FillProductListBox method. You may remember that the code for this method in the Product Maintenance form in figure 13-11 of the last chapter had to use a for loop along with the indexer of the ProductList class to process the product list. In contrast, because the ProductList class in this chapter inherits the List<Product> class, I was able to use a for each loop to process the product list. You’ll learn more about the features that make it possible to process a collection this way in the next chapter.

You can also see polymorphism at work in this for each loop. Here, the statement that adds the text to the items collection of the list box calls the GetDisplayText method for each product. Because GetDisplayText is a virtual method that’s overridden by both the Book and Software classes, this code calls the GetDisplayText method of the Book class for Book objects and the GetDisplayText method of the Software class for Software objects. To confirm that’s what’s happening, you can look back to figures 14-10 and 14-11 to see the differences between these two methods, and you can look back to figure 14-8 to see the differences in the resulting display.

```
public ref class frmProductMain : public System::Windows::Forms::Form
{
public: frmProductMain()
{
    InitializeComponent();
}

private: static ProductList^ products = gcnew ProductList();

private: System::Void frmProductMain_Load(System::Object^ sender,
    System::EventArgs^ e)
{
    products->Fill();
    FillProductListBox();
}

private: void FillProductListBox()
{
    lstProducts->Items->Clear();
    for each (Product^ p in products)
    {
        lstProducts->Items->Add(p->GetDisplayText("t"));
    }
}

private: System::Void btnAdd_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    frmNewProduct^ newForm = gcnew frmNewProduct();
    Product^ product = newForm->GetNewProduct();
    if (product != nullptr)
    {
        products->Add(product);
        products->Save();
        FillProductListBox();
    }
}

private: System::Void btnDelete_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    int i = lstProducts->SelectedIndex;
    if (i != -1)
    {
        Product^ product = products[i];
        String^ message = "Are you sure you want to delete "
        + product->Description + "?";
        Windows::Forms::DialogResult button =
        MessageBox::Show(message, "Confirm Delete",
        MessageBoxButtons::YesNo);
        if (button == Windows::Forms::DialogResult::Yes)
        {
            products->Remove(product);
            products->Save();
            FillProductListBox();
        }
    }
}

private: System::Void btnExit_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    this->Close();
}
};
```

## The code for the New Product form

Figure 14-14 shows the code for the New Product form. Here, you can see that an event handler for the CheckedChanged event of the Book radio button is used to set the Text and Tag properties of the third label control to reflect the radio button that's selected. This works because the Checked property of the Book radio button changes regardless of whether the user selects the Book or Software option. Then, within the CheckedChanged event handler, the Checked property of the Book radio button is tested to determine which option is selected. The Checked property of the Book radio button is also tested in the event handler for the Click event of the Save button to determine whether it should create a Book or Software object. Last, the IsValidData method in this form uses the IsPresent method of the Validator class to validate the author or version that the user enters.

```
public ref class frmNewProduct : public System::Windows::Forms::Form
{
public: frmNewProduct()
{
    InitializeComponent();
}
private: static Product^ product = nullptr;
public: Product^ GetNewProduct()
{
    this->ShowDialog();
    return product;
}
private: System::Void rbBook_CheckedChanged(System::Object^ sender,
    System::EventArgs^ e)
{
    if (rbBook->Checked)
    {
        lblAuthorOrVersion->Text = "Author: ";
        txtAuthorOrVersion->Tag = "Author";
    }
    else
    {
        lblAuthorOrVersion->Text = "Version: ";
        txtAuthorOrVersion->Tag = "Version";
    }
    txtCode->Focus();
}
private: System::Void btnSave_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    if (IsValidData())
    {
        if (rbBook->Checked)
        {
            product = new Book(txtCode->Text, txtDescription->Text,
                txtAuthorOrVersion->Text, Convert::ToDouble(txtPrice->Text));
        }
        else
        {
            product = new Software(txtCode->Text, txtDescription->Text,
                txtAuthorOrVersion->Text, Convert::ToDouble(txtPrice->Text));
            this->Close();
        }
    }
}
private: bool IsValidData()
{
    return Validator::IsPresent(txtCode) &&
        Validator::IsPresent(txtDescription) &&
        Validator::IsPresent(txtAuthorOrVersion) &&
        Validator::IsPresent(txtPrice) &&
        Validator::IsDouble(txtPrice);
}
private: System::Void btnCancel_Click(System::Object^ sender,
    System::EventArgs^ e)
{
    this->Close();
}
}
};
```

Figure 14-14 The code for the New Product form

## Object types and casting

Now that you've learned the basics of inheritance and you've seen an example of an application that uses it, you're ready to learn some additional techniques that are often required when you work with inheritance. That includes casting objects and getting information about an object's type.

### How to use the Type class to get information about an object's type

As you know, the System::Object class includes a GetType method that you can use to get a Type object that represents the type of a .NET object. Figure 14-15 lists some of the members of the Type class that you can use to get information about an object. For example, you can use the Name property to get the name of a type, such as “Object” or “String,” you can use the Namespace property to get the name of the namespace that contains a type, such as “System.” and you can use the FullName property to get the fully qualified name of a type, such as “System.String.” In addition, you can use the BaseType property to get a Type object that represents the type of the class that a type inherits.

The first example in this figure shows how you can use these properties to display information about an object. Here, the GetType method is used to get information about an Object object. Notice that even though the variable has a type of Object, the Type object that’s returned by the GetType method represents a String object since a string value is assigned to the object.

The second example shows how you can code an if statement to test an object’s type. Here, I simply called the Object object’s GetType method to get a Type object. Then, I compared the Name property of that object to a string to determine if the object is of type String.

The third example shows another way to test an object’s type. Here, I used the static GetType method of the Type class to get a Type object for the String class of the System namespace. Then, I compared this type object to the Type object that’s returned by the GetType method of the Object object. Note that when you use the GetType method of the Type class, you must supply the fully qualified name of the class you want to get a Type object for.

Although the examples in this figure show how to use the Type class with .NET classes, you can also use this class with classes that you develop. If you do that, though, you should know that when you add a class to a Windows Forms project, the class is not included in a namespace by default. Because of that, the Namespace property of the Type object for that class will return an empty string, and the FullName property will return just the name of the type.

As you’ll learn in chapter 16, though, you’ll typically store the classes you develop in a separate class library project. Then, you can specify the namespace you want to contain those classes. In that case, the Namespace property of a Type object for any class in the library will return the name of the namespace, and the FullName property will include the name of the namespace.
