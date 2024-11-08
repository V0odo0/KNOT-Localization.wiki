### Changing Language

```c#
KnotLanguageData targetLanguage = KnotLocalization.Manager.Languages.FirstOrDefault(d => d.SystemLanguage == SystemLanguage.English);
if (targetLanguage != null)
    KnotLocalization.Manager.LoadLanguage(targetLanguage);
```

### Subscribing to Language Loaded callback

```c#
KnotLocalization.Manager.StateChanged += state =>
{
    if (state == KnotManagerState.LanguageLoaded)
    {
        //Selected or startup language is loaded
    }
};
```

### Getting Text Value

```c#
string myLocalizedText = "myKey".Localize();

//or

string myLocalizedText = KnotLocalization.GetText("myKey");

//or

string myLocalizedText = KnotLocalization.Manager.GetTextValue("myKey").Value;

//or

KnotTextKeyReference myKeyRef = new KnotTextKeyReference("myKey");
string myLocalizedText = myKeyRef.Value;
```

### Plural Forms

You can add plural form for any Text Key by adding `.PluralForm` at the end of the Key name. 

```C#
// Items.Apple = Apple
// Items.Apple.Many = Apples

var appleWithPluralForm = "Items.Apple".Localize(KnotPluralForm.Many); //Apples
```


### Subscribing to Text Updated callback

```c#
void OnEnable()
{
    KnotLocalization.RegisterTextUpdatedCallback("myKey", TextUpdated);
}

void OnDisable()
{
    KnotLocalization.UnRegisterTextUpdatedCallback("myKey", TextUpdated);
}

void TextUpdated(string text)
{
    //Do something with localized text assigned to myKey 
}
```

or

```c#
KnotTextKeyReference myKeyRef = new KnotTextKeyReference("myKey");
myKeyRef.ValueUpdated += text =>
{
    //Do something with localized text assigned to myKey
};
```



### Accessing Metadata

Database

```c#
MyCustomMetadata myMetadata = KnotLocalization.Manager.Database.Settings.Metadata.OfType<MyCustomMetadata>().FirstOrDefault();
```

Selected Language

```c#
MyCustomMetadata myMetadata = KnotLocalization.Manager.SelectedLanguage.Metadata.OfType<MyCustomMetadata>().FirstOrDefault();
```

Text Key

```c#
MyCustomMetadata myMetadata = KnotLocalization.Manager.GetTextValue("MyKey").Metadata.OfType<MyCustomMetadata>().FirstOrDefault();
```

### Creating simple Database from scratch at runtime

```c#
void Awake()
{
    KnotDatabase myDatabase = ScriptableObject.CreateInstance<KnotDatabase>();

    KnotLanguageData myLanguage = new KnotLanguageData(SystemLanguage.English);
    KnotTextCollection myTextCollection = ScriptableObject.CreateInstance<KnotTextCollection>();
    myTextCollection.Add(new KnotTextData("myKey", "myText"));

    myLanguage.CollectionProviders.Add(new KnotAssetCollectionProvider(myTextCollection));
    myDatabase.Languages.Add(myLanguage);

    KnotLocalization.Manager.SetDatabase(myDatabase);
    KnotLocalization.Manager.LoadLanguage(myLanguage);

    KnotLocalization.Manager.StateChanged += OnStateChanged;
}

void OnStateChanged(KnotManagerState state)
{
    if (state == KnotManagerState.LanguageLoaded)
    {
        Debug.Log(KnotLocalization.GetText("myKey")); //myText
    }
}
```