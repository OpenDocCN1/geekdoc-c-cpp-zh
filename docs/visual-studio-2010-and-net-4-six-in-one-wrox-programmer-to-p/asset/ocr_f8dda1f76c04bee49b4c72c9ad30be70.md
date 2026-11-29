# LISTING 6-10 (continued)

```
ICClassificationType _nonTextClassification;
Dictionary<string, string> _fileAssociations =
    new Dictionary<string, string>();
int _maxAssocLength;

internal FileAssociationClassifier(IClassificationTypeRegistryService registry)
{
    _textClassification = registry.GetClassificationType("*textTypeFileAssoc*");
    _nonTextClassification =
        registry.GetClassificationType("*nonTextTypeFileAssoc*");
    foreach (var element in
        from item in Registry.ClassesRoot.GetSubKeyNames()
        where name.StartsWith(".*")
        select new
        {
            Name = name,
            RegKey = Registry.ClassesRoot.OpenSubKey(name, false)
        })
    select new
    {
        Key = item.Name.ToLower(),
        ContentType = (item.RegKey.GetValue("Content Type") ?? "").ToString()
    })
    _fileAssociations.Add(element.Key, element.ContentType);
    _maxAssocLength = _fileAssociations.Keys.Max(item => item.Length);
}

public IList<ClassificationSpan> GetClassificationSpans(SnapshotSpan span)
{
    var text = span.Snapshot.GetText(span);
    List<ClassificationSpan> classifications = new List<ClassificationSpan>();
    int searchOffset = 0;
    do
    {
        int wordStart = text.IndexOf("*", searchOffset);
        if (wordStart == -1 || wordStart > text.Length - 1) break;
        if (length > text.Length - wordStart)
            length = _maxAssocLength;
        string keyFound = null;
        for (int i = length; i > 1; i--)
        {
            var toSearch = text.Substring(wordStart, i).ToLower();
            if (_fileAssociations.ContainsKey(toSearch))
            {
                keyFound = toSearch;
                break;
            }
        }
        if (keyFound == null)
        {
            searchOffset = wordStart + 1;
```