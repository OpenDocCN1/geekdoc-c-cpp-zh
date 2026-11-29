The text buffer keeps track of its Properties, one of which is stored with the key OrdinaryClassifier, and the instance behind is the custom classifier. The GetClassifier method's body simply queries the properties of the text buffer for this instance, and, if that cannot be found, it simply instantiates it with the delegate specified.

```
return buffer.Properties.GetOrCreateSingletonProperty<OrdinaryClassifier>(
 delegate ( return new OrdinaryClassifier(ClassificationRegistry); ));
```

The first call to GetOrCreateSingletonProperty does the instantiation, and immediately stores the classifier instance among the properties. Any subsequent call will result in returning the classifier from the Properties collection.

> Note that the classification type registry instance is passed to the classifier's constructor.

Now, let's focus on the OrdinaryClassifier class that is responsible for classifying a span of text. This class implements the IClassifier interface defining the ClassificationChanged event and the GetClassificationSpans method. The key of the implementation is the method that takes an immutable span of text (as an instance of SnapshotSpan) and provides a list of ClassificationSpan objects describing spans that could be classified with the classifier.

The template's default implementation creates one element on the result list that is the full span of input text declared as one with the "ordinary" classification:

```
public IList<ClassificationSpan> GetClassificationSpans(SnapshotSpan span)
{
    List<ClassificationSpan> classifications = new List<ClassificationSpan>();
    classifications.Add(new ClassificationSpan(new SnapshotSpan(span.Snapshot,
        new Span(span.Start, span.Length)), _classificationType));
    return classifications;
}
```

The "ordinary" classification is represented by the _classificationType field initialized in the class constructor. The constructor uses the classification type registry instance you passed in the provider.

```
internal OrdinaryClassifier(IClassificationTypeRegistryService registry)
{
    _classificationType = registry.GetClassificationType("ordinary");
}
```

As you can see, the classifier is very simple. One more detail not yet mentioned is the Classification Changed event. This event is raised when a change outside of a certain text span could change the classification in the text span. A good example is when you type a /* comment block token (/*). All the text following this token might change the classification, because former language elements such