```
public void StressTestCaseConstructorTest()
{
    ...
    StressTestCase target = new StressTestCase(
        girderMaterial,
        crossSection,
        lengthInMm,
        heightInMm,
        widthInMm);
    ...
    Assert.AreEqual(expected, target.ToString());
}
```

5. Update the `StressTestCaseConstructorTest1` method and resolve the errors by performing the following tasks:

+   a. Comment out the five existing `Assert` statements.

+   b. Before the method creates the `target` object, create a new string that contains the expected result from a default `StressTestCase` class. This string is the same as the string that the previous test expects.

+   c. At the end of the method, add an `Assert` statement that checks whether the expected string matches the output of the `target.ToString` method.

Your code should resemble the following code example.

```
public void StressTestCaseConstructorTest1()
{
    string expected = "Material: StainlessSteel, CrossSection: IBeam, Length: 400mm, Height: 20mm, Width: 15mm, No Stress Test Performed";
    StressTestCase target = new StressTestCase();
    //Assert.AreEqual(Material.StainlessSteel, target.girderMaterial);
    //Assert.AreEqual(CrossSection.IBeam, target.crossSection);
    //Assert.AreEqual(4000, target.lengthInMm);
    //Assert.AreEqual(20, target.heightInMm);
    //Assert.AreEqual(15, target.widthInMm);
    Assert.AreEqual(expected, target.ToString());
}
```

6. Rebuild the solution and correct any errors:

+   * On the **Build** menu, click **Build Solution**.

7. Run all of the tests in the solution, and then verify that all of the tests execute successfully:

+   a. On the **Test** menu, point to **Run**, and then click **All Tests in Solution**.