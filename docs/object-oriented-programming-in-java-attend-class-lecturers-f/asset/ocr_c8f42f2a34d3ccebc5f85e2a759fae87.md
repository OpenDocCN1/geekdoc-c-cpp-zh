```
{
System.out.println("****Package Example Demo****");
// Only CompanyA has KeralaPackage
KeralaPackage keralaPackageInA=new KeralaPackage();
keralaPackageInA.ShowPrice();
//Only CompanyB has AndamanPackage
AndamanPackage companyBAndamanPackage=new AndamanPackage();
companyBAndamanPackage.ShowTariff();
//Company A and B both have package for //Goa.
tour.company.a.GoaPackage companyAGoaPackage=new
tour.company.a.GoaPackage();
//GoaPackage companyAGoaPackage=new //GoaPackage();
companyAGoaPackage.ShowPrice();
tour.company.b.GoaPackage companyBGoaPackage=new
tour.company.b.GoaPackage();
companyBGoaPackage.ShowTariff();
}
}
```

# Output:

![](bbox=[0.05, 0.6, 0.45, 0.78])

# Note:

+   1. Remember that in Java, all classes in java.lang package, are imported by default.
+   2. You must remember the visibility control mechanism with the following table:

| public | protected | private | Default/No |
|---|---|---|---|