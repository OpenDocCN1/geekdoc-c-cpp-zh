```
{
// ...
vector<shared_ptr<Asteroid>> va(100);
for (int i=0; i<va.size(); ++i) {
// ... calculate neighbors for new asteroid ...
va[i].reset(new Asteroid(weak_ptr<Asteroid>(va[neighbor])));
launch(i);
}
// ...
}
```

Obviously, I radically simplified “the owner” and gav e each new Asteroid just one neighbor. The key is that we give the Asteroid a weak_ptr to that neighbor. The owner keeps a shared_ptr to represent the ownership that’s shared whenever an Asteroid is looking (but not otherwise). The collision calculation for an Asteroid will look something like this:

```
void collision(weak_ptr<Asteroid> p)
{
if (auto q = p.lock()) {
// p.lock retur ns a shared_ptr to p’s object
// ... that Asteroid still existed: calculate ...
}
else {
```