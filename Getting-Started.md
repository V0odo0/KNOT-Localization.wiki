### Installation

Download and import package. [KnotProjectSettings](ds_project_settings.md) asset will be created under your root `Assets` folder upon further interactions. You are able to move this asset to any subfolder in your project.

### Creating Database

Open `Tools/KNOT Localization/Database Editor` window and create new [Database](ds_database.md) asset as suggested.
> You can also create new Database via `Create/KNOT Localization/Database` project window context menu 

Mark your Database as Default in `Edit/Project Settings.../KNOT Localization`

![gs_13](https://user-images.githubusercontent.com/10213769/163725067-f7746969-95bd-4539-9063-a5ea0f5cc60e.png)
![](Images/gs_13.png)
### Adding Text Collection


3.1 Switch back to **Database Editor** window and open **Languages** tab. Click **+** to select Culture Name and create new [Language](ds_language_data.md).

![](Images/gs_5.png)

3.2 Select newly created Language and add Asset [Collection Provider](ds_collection_providers.md) to **Item Collection Providers**.

![](Images/gs_6.png)

3.3 Create and assign new [Text Collection](ds_item_collections.md) asset to **Asset Collection Provider**.

![](Images/gs_7.png)

3.4 Open **Settings** tab, create and assign new [Text Key Collection](ds_key_collections,md) asset.

![](Images/gs_8.png)

### 4. Adding Text Keys

4.1 Open **Texts** tab and create new **Key**.

![](Images/gs_9.png)

4.2 Select newly created Key, click **+** to add new value to the corresponding **Language**

![](Images/gs_11.png)

4.3 Enter localized text.

![](Images/gs_10.png)

### 5. Testing Components

5.1 Make sure that your project has **Unity UI** package installed in [Package Manager](https://docs.unity3d.com/Manual/upm-ui.html).

5.2 Create new Game Object with Unity's native **Text** component and attach **Localized UI Text** component.

![](Images/gs_12.png)

5.3 Assign previously created Key to [Key Reference](ds_key_reference.md) field.

![](Images/gs_14.png)

5.4 Hit **Play**. Localized text will be assigned to **Text** component.

![](Images/gs_15.png)