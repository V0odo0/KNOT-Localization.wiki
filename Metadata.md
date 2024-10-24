**Metadata** objects stores custom data and implements additional logic in localization pipeline.

Metadata can be part of three scopes:
* `Database`-wide metadata applies to all Languages and all Keys
* `Language`-wide metadata applies to all Keys for specific Language
* `Key` metadata affects only specific Key

> Editor-only Metadata will not be included in build

## Implementing your own Metadata
You can define your own custom Metadata class by implementing `IKnotMetadata` interface.

Example:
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

> [!NOTE]
> Custom IKnotMetadata implementation should have no constructor or at least one public constructor without arguments.
>
> If you decide to remove, change the name, namespace or assembly of custom class you will get serialization error and possibly lose data. As a temporary solution, add ```[MovedFrom(false, null, "OldNamespaceName", "OldClassName")]``` attribute to your class before making those changes.

## Runtime Text Formatter example

```C#
[Serializable]
public class PlayerNameFormatter : IKnotTextFormatterMetadata
{
    public string Placeholder;

    public object Clone() => new PlayerNameFormatter();
    
    public void Format(StringBuilder sb, CultureInfo cultureInfo)
    {
        sb.Replace(Placeholder, MyGameManager.Instance.GetPlayerName());
    }
}
```

![image](https://github.com/user-attachments/assets/3fe010fd-dc6c-4bec-8232-855344ff7b4b)

![image](https://github.com/user-attachments/assets/dadbc732-9582-4028-997e-41d7533556c8)