```
```cpp
const list<CAnnotation*> *plstAnnotation =
    sm.GetAnnotationListCopy();
for(it_an = (*plstAnnotation).begin(); it_an != (*plstAnnotation).
    end(); it_an++)
{
    pAn = new CAnnotation(**it_an);
    m_lstAnnotation.push_back(pAn);
}
}
```
```

The developer will have noticed the call to GetAnnotationListCopy() in the copy constructor given earlier; this accessor function obtains the address of the annotation list which is then assigned to the pointer-to-a-constant list of CAnnotation pointers, i.e., "const list<CAnnotation*> *plstAnnotation". Hence, add a public member function to the CSysModel class with the prototype, const list<CAnnotation*> *CSystemModel::GetAnnotationListCopy() const, and edit it as shown.

```
```cpp
const list<CAnnotation*> *CSystemModel::GetAnnotationListCopy() const
{
    // For the fn. to be const, a pointer-to-const type is returned.
    return &m_lstAnnotation;
}
```
```

The function is necessarily constant, in order to satisfy the constant nature of the incoming "sm" argument to the copy constructor, and hence the address of the annotation list returned, "&m_lstAnnotation" must also be constant, as reflected by the accessor method's return type: "const list<CAnnotation*> *". The retrieved annotation list is iterated over and new CAnnotation objects created using the CAnnotation copy constructor, the iterator, "it_an", is dereferenced once to access the pointer-to-CAnnotation, and then a second time to access the CAnnotation object, which is ultimately passed as a reference-to-a-constant CAnnotation object to the copy constructor. The address of the new annotation object, stored in "pAn", is then added to the member list, "m_lstAnnotation", of the CSystemModel object under construction.

# 30.9.2.3 Augment the CSysModel Assignment Operator

The CSysModel assignment operator, CSysModel::operator=(), is used in both the CDiagramEngDoc editing functions, OnEditUndo() and OnEditRedo(), to assign a system model in the list, "m_lstSystemModel", to the current (in vogue) model, "m_SystemModel", i.e., "m_SystemModel.operator=(*pSysModel)", where "pSysModel" is the address of a system model in the list. The assignment operator should be augmented in a similar manner to the copy constructor, as shown in bold in the following.

```
```cpp
CSysModel &CSysModel::operator=(const CSysModel &sm)
{
    int i = 0;
    int ncols = 0;
    int *tour_vec_copy = NULL;
    CAnnotation *pAn = NULL;
    CBlock *pBlock = NULL;
    CConnection *pCon = NULL;
    list<CAnnotation*>::const_iterator it_an;
    list<CBlock*>::const_iterator it_blk;
    list<CConnection*>::const_iterator it_con;
    list<int*>::const_iterator it_tr;
```
```