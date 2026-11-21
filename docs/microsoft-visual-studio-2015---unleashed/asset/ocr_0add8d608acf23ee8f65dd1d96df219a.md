```
public IActionResult Delete(int id)
{
    Customer customer =
        db.Customers.FirstOrDefault(x => x.Id == id);
    db.Customers.Remove(customer);
    db.SaveChanges();

    return RedirectToAction("Index");
}
```