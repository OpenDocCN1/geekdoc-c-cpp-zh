The next test is a bit more interesting. The ObjectPool should not give out the same Serial object twice (unless it is explicitly released). This test checks the exclusivity property of the ObjectPool by creating a pool with a fixed chunk size and retrieving exactly that many objects. If the pool is properly dishing out unique objects, none of their serial numbers should match. Note that this test only covers objects created as part of a single chunk. A similar test for multiple chunks would be an excellent idea.

```
void ObjectPoolTest::testExclusivity()
{
    const size_t poolSize = 5;
    ObjectPool<Serial> myPool(poolSize);
    set<size_t> seenSerials;
    for (size_t i = 0; i < poolSize; i++) {
        shared_ptr<Serial> nextSerial = myPool.acquireObject();
        // Assert that this number hasn't been seen before.
        CPPUNIT_ASSERT(seenSerials.find(nextSerial->getSerialNumber()) ==
            seenSerials.end());
        // Add this number to the set.
        seenSerials.insert(nextSerial->getSerialNumber());
    }
}
```

Code snippet from ObjectPoolTest\ObjectPoolTest.cpp

This implementation uses the set container from the STL. Consult Chapter 12 for details if you are unfamiliar with this container.

The final test (for now) checks the release functionality. Once an object is released, the ObjectPool can give it out again. The pool shouldn't create additional chunks until it has recycled all released objects. This test first retrieves a Serial from the pool and records its serial number. Then, the object is immediately released back into the pool. Next, objects are retrieved from the pool until either the original object is recycled (identified by its serial number) or the chunk has been used up. If the code gets all the way through the chunk without seeing the recycled object, the test fails.

```
void ObjectPoolTest::testRelease()
{
    const size_t poolSize = 5;
    ObjectPool<Serial> myPool(poolSize);
    shared_ptr<Serial> originalSerial = myPool.acquireObject();
    size_t originalSerialNumber = originalSerial->getSerialNumber();
    // Return the original object to the pool.
    myPool.releaseObject(originalSerial);
    // Now make sure that the original object is recycled before
    // a new chunk is created.
    bool wasRecycled = false;
    for (size_t i = 0; i < poolSize; i++) {
        shared_ptr<Serial> nextSerial = myPool.acquireObject();
        if (nextSerial->getSerialNumber() == originalSerialNumber) {
            wasRecycled = true;
```