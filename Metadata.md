**Metadata** objects stores custom data and implements additional logic in localization pipeline.

Metadata can be part of three scopes:
* `Database`-wide metadata applies to all Languages and all Keys
* `Language`-wide metadata applies to all Keys for specific Language
* `Key` metadata affects only specific Key

> Editor-only Metadata will not be included in build

## Custom Metadata
You can define your own custom Metadata class by implementing `IKnotMetadata` interface.

```C#
[Serializable]
[KnotMetadataInfo("Prefix", KnotMetadataInfoAttribute.MetadataScope.Text, AllowMultipleInstances = true)]
public class KnotPrefixMetadata : IKnotTextFormatterMetadata
{
    public string Prefix
    {
        get => _prefix;
        set => _prefix = value;
    }
    [SerializeField] private string _prefix;


    public KnotPrefixMetadata() { }

    public KnotPrefixMetadata(string prefix)
    {
        _prefix = prefix;
    }

    public object Clone() => new KnotPrefixMetadata(Prefix);

    public void Format(StringBuilder sb)
    {
        sb.Insert(0, Prefix);
    }

    public void Format(StringBuilder sb, CultureInfo cultureInfo) => Format(sb);
}
```

> Custom IKnotMetadata implementation should have no constructor or at least one public constructor without arguments.