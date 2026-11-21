# The code for the Product Maintenance form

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
    lstProducts->Items->Add(p->GetDisplayText("t"));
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