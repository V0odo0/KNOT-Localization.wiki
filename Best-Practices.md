Recommendations for maintaining data integrity when switching to/from another localization system.

Create a wrapper class that inherits from `KnotTextKeyReference` or `KnotAssetKeyReference`.
```C#
[Serializable]
public class TextKeyReference : KnotTextKeyReference
{

}
```

Before switching to another localization system or removing KNOT Localization without losing key stored in `TextKeyReference` define `_key` property.

```C#
[Serializable]
public class TextKeyReference
{
    [SerializeField] private string _key;
}
```

For getting localized values in code use `string.Localize` extension methods instead of directly calling `KnotLocalization.GetText`.

```C#
Debug.Log("UI.Start".Localize());
```