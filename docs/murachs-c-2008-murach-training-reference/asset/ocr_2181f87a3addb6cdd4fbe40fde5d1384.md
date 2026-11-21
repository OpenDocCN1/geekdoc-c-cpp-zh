# A class that works with a binary file

```
using namespace System;
using namespace System::IO;
using namespace System::Collections::Generic;

public ref class ProductDB
{
	private: static String^ dir = L"C:\\C++ 2008\\Files\\";
	private: static String^ path = dir + L"Products.dat";

	public: static List<Product^>^ GetProducts()
	{
		if (!Directory::Exists(dir))
			Directory::CreateDirectory(dir);

		BinaryReader^ binaryIn =
		gcnew BinaryReader(
		gcnew FileStream(path, FileMode::OpenOrCreate, FileAccess::Read));

		List<Product^>^ products = gcnew List<Product^>();
		while (binaryIn->PeekChar() != -1)
		{
			Product^ product = gcnew Product();
			product->Code = binaryIn->ReadString();
			product->Description = binaryIn->ReadString();
			product->Price = binaryIn->ReadDouble();
			products->Add(product);
		}
		binaryIn->Close();

		return products;
	}

	public: static void SaveProducts(List<Product^>^ products)
	{
		BinaryWriter^ binaryOut =
		gcnew BinaryWriter(
		gcnew FileStream(path, FileMode::Create, FileAccess::Write));

		for each (Product^ product in products)
		{
			binaryOut->Write(product->Code);
			binaryOut->Write(product->Description);
			binaryOut->Write(product->Price);
		}
		binaryOut->Close();
	}
}
```