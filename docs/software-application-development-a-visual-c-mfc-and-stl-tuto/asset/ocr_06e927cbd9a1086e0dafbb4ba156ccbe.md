```
CSystemModel *pSystemModel = NULL;

// Place an empty model in the list to begin with representing an
empty palette
if (m_lnIndexSystemModel == 0)
{
    // Copy constructor called to construct a copy of a system model
    pSystemModel = new CSystemModel (m_SystemModel);

    pSystemModel->DeleteBlockList ();
    pSystemModel->DeleteConnectionList ();
    pSystemModel->DeleteSourceOutputLoopLists ();
    m_lstSystemModel.push_back (pSystemModel);
}

// Determine start point for erase
it_sm_erase_start = m_lstSystemModel.end (); // initialize iterator
to the end of the array
it_sm = m_lstSystemModel.begin (); // initialize iterator
to the beginning of the array
for (i=0; i<m_lnSystemModels; i++)
{
    if (i == (m_lnIndexSystemModel + 1))
    {
    it_sm_erase_start = it_sm;
    break;
    }
    else
    {
    it_sm++;
    }
}

// Delete unwanted elements and then erase the portion of the list
for (it_sm = it_sm_erase_start; it_sm != m_lstSystemModel.end ();
it_sm++)
{
    delete (*it_sm); // delete the ptr-to-CSystemModel pointed to
by it_sm
}
m_lstSystemModel.erase (it_sm_erase_start, m_lstSystemModel.end ());

// Create a new system model using the class member m_SystemModel and
the copy constructor
pSystemModel = new CSystemModel (m_SystemModel);

// Put address of the newly created system model at the back of
m_lstSystemModel.
m_lstSystemModel.push_back (pSystemModel);

// If list too big delete the first element and take it off the list
list_size = m_lstSystemModel.size ();
if (list_size > m_lnSystemModels)
{
    it_sm = m_lstSystemModel.begin ();
    delete (*it_sm); // delete the ptr-to-CSystemModel pointed to
by it_sm
    m_lstSystemModel.pop_front ();
}
```