```
catch (InvalidBasisException e) {
}
```

# ## Get It to Compile

To do this, we have to alter the declaration of firstMomentAbout so that it throws an InvalidBasisException.

```
public double firstMomentAbout(double point)
throws InvalidBasisException {
	double numerator = 0.0;
	for (Iterator it = elements.iterator(); it.hasNext(); ) {
		double element = ((Double)(it.next())).doubleValue();
		numerator += element * point;
	}
	return numerator / elements.size();
}
```

But that doesn't compile. The compiler errors tell us that we have to actually throw the exception if it is listed in the declaration, so we go ahead and write the code.

```
public double firstMomentAbout(double point)
throws InvalidBasisException {
	if (element.size() == 0)
		throw new InvalidBasisException("no elements");
	double numerator = 0.0;
	for (Iterator it = elements.iterator(); it.hasNext(); ) {
		double element = ((Double)(it.next())).doubleValue();
		numerator += element * point;
	}
	return numerator / elements.size();
}
```

Test-Driven Development (TDD)

# ## Make It Pass

Now our tests pass.

# ## Remove Duplication

There isn't any duplication in this case.