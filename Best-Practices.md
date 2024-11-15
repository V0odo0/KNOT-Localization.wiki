Recommendations for long-term projects to maintain data integrity when switching to/from another localization system.

## Use your own wrappers

1. Create a wrapper class that inherits from `KnotTextKeyReference` or `KnotAssetKeyReference`. That way, you no longer need to directly use `KNOT.Localization` classes and define `using KNOT.Localization` namespace in your code.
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

2. Create and use your own component scripts that inherits from `KnotLocalized*` components.

```C#
public class MyLocalizedTextComponent : KnotLocalizedTextMeshProUGUI
{
    
}
```

```C#
public class MyLocalizedTextComponent : KnotLocalizedTextMeshProUGUI, ISerializationCallbackReceiver
{
    [SerializeField, HideInInspector] private string _backupKey;

    public void OnBeforeSerialize() { }

    public void OnAfterDeserialize()
    {
        //Backup KeyReference.Key to local field before removing KnotLocalizedTextMeshProUGUI inheritance
        _backupKey = this.KeyReference.Key;
    }
}
```

![image](https://github.com/user-attachments/assets/fab73633-cb54-4e6e-a2fa-e3307daa2160)


3. For getting localized values in code use `string.Localize` extension methods instead of directly calling `KnotLocalization.GetText`.

```C#
Debug.Log("UI.Start".Localize());
```
