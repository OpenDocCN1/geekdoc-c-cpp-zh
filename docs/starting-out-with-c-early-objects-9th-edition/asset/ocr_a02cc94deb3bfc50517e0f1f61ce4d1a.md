# Program 19-5 (continued)

```
Person *pAbel = eve.addChild(new Person("Abel", male));
adam.addChild(pAbel);
// Abel and Joan are parents of Missy
Person *pMissy = joan.addChild("Missy", female);
pAbel->addChild(pMissy);
// Output all the people
cout << "Here are all the people:\n\n";
cout << adam << eve;
cout << *pAbel << joan;
cout << *pMissy << "\n";
// Print parents of Missy
cout << "Missy's parents are: " << endl;
for (unsigned int k = 0; k < pMissy->getNumParents(); k++)
{
    Person * p = pMissy->getParent(k);
    switch(p->getGender())
    {
    case female : cout << "\tMother: "; break;
    case male: cout << "\tFather: "; break;
    }
    cout << p->getName() << endl;
}
return 0;
}
```

# Program Output

```
Here are all the people:
<person name = Adam>
<children> Abel </children>
</person>
<person name = Eve>
<children> Abel </children>
</person>
<person name = Abel>
<parents> Eve Adam </parents>
<children> Missy </children>
</person>
<person name = Joan>
<children> Missy </children>
</person>
<person name = Missy>
<parents> Joan Abel </parents>
</person>
Missy's parents are:
    Mother: Joan
    Father: Abel
```