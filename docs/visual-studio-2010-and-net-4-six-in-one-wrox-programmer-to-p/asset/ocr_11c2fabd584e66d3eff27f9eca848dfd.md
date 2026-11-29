The placeholders between dollar signs will be replaced with the associated Value attribute in all files having a true value in their ReplaceParameters attribute. Let's assume one of your files in the template looks like this:

```
using System;

namespace MyRootNamespace
{
    public class $ClassName$
    {
        public $ClassName$(IdPropertyType $_idProperty$,
            string $_displayPropertyName$)
        {
            $idPropertyName$ = _idPropertyName;
            $DisplayPropertyName$ = _displayPropertyName$;
        }

        public $idPropertyType$ $idPropertyName$ { get; private set; }
        public string $displayNameProperty$ { get; private set; }
    }
}
```

The template system will replace the placeholders with their proposed values in the <CustomParameters> section of the manifest file. For the previous file, the following source code will be added to the project:

```
using System;

namespace MyRootNamespace
{
    public class EventClass
    {
        public EventClass(long _SeqNo,
            string _ShortName)
        {
            SeqNo = _SeqNo;
            ShortName = _ShortName;
        }

        public long SeqNo { get; private set; }
        public string ShortName { get; private set; }
    }
}
```

Similar to the predefined template parameters, custom parameters also work for filenames. For example, you could use the $ClassName$ custom parameter in the <ProjectItems> section like this:

```
<ProjectItems>
<!- ... ->
<ProjectItem ReplaceParameters="true" TargetFileName="$ClassName$.cs">
```