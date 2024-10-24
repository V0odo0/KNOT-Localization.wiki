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


