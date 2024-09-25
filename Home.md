### Installation

Download and import package. [KnotProjectSettings](ds_project_settings.md) asset will be created under your root `Assets` folder upon further interactions. You are able to move this asset to any subfolder in your project.

### Creating Database

Open `Tools/KNOT Localization/Database Editor` window and create new [Database](ds_database.md) asset as suggested.
> You can also create new Database via `Create/KNOT Localization/Database` project window context menu 

Mark your Database as Default in `Edit/Project Settings.../KNOT Localization`

![gs_13](https://user-images.githubusercontent.com/10213769/163725067-f7746969-95bd-4539-9063-a5ea0f5cc60e.png)
![](Images/gs_13.png)
### Adding Key Collection
Open `Settings` tab, create and assign new [Text Key Collection](ds_key_collections,md) asset.

![gs_8](https://user-images.githubusercontent.com/10213769/163725686-0e2faa50-e0d8-4ded-afdc-d65057f9ca1a.png)
### Adding Language

Open `Languages` tab. Click `+` to select language Culture Name and create new [Language](ds_language_data.md).

![gs_5](https://user-images.githubusercontent.com/10213769/163725176-97409778-0164-4845-9238-354d2b27245c.png)

### Adding Text Collection

Select newly created language and add `Asset` in `Item Collection Providers` list. Create and assign new [Text Collection](ds_item_collections.md) asset.

![gs_6](https://user-images.githubusercontent.com/10213769/163725557-fe092b1d-0fe6-49f1-a96f-30820cadbdd7.png)

### Adding Text Key

Open `Texts` tab and create new `Key`.

![gs_9](https://user-images.githubusercontent.com/10213769/163725791-41c2f719-d759-495a-8fd9-95f817c2feb4.png)

Select newly created key, click `+` to add localized value to the corresponding `Language` and type localized value.

![gs_11](https://user-images.githubusercontent.com/10213769/163725824-af7465bd-9614-4f99-9a13-4f3b655c823c.png)

### Testing

Make sure that your project has **Unity UI** package installed in [Package Manager](https://docs.unity3d.com/Manual/upm-ui.html). Create new Game Object with Unity's native `Text` component and attach `Localized UI Text` component.

![gs_12](https://user-images.githubusercontent.com/10213769/163725889-46a7e010-8f36-4657-96e6-f303e9ea4768.png)

Assign previously created Key to [Key Reference](ds_key_reference.md) field.

![gs_14](https://user-images.githubusercontent.com/10213769/163725913-4ebd0f86-115a-4082-b1aa-840d3d48d11b.png)

Hit `Play`.
