The game loads mods from two different directories on your disk:

* `<user-directory>/Documents/Timberborn/Mods` - the default location for local mods, as well as those downloaded from [[mod.io|https://mod.io/g/timberborn]]. Mods created using [[templates|Mod-templates]] within the game and mods built by the [[Mod Builder]] are also stored here.
* `<steam-directory>/steamapps/workshop/content/1062090` - Steam’s internal directory, where mods downloaded from the Steam Workshop are stored. You generally shouldn’t place anything here manually, but it can be useful to inspect mods created by other users.

---

## Mod manager

When the game detects at least one mod in either of the directories listed above, it displays the **Mod Manager** on launch. You can skip it automatically by using the `-skipModManager` command-line argument. This can be set, for example, in the game’s launch options on Steam or in the **Custom arguments** field of the [[Mod Builder]].

**Mod Manager** is also available from the game’s main menu. It includes additional options such as creating mods from templates, downloading them via the Steam Overlay, and opening the upload panel described below.

---

## Uploading mods to Steam Workshop

To upload a mod to the Steam Workshop, use the in-game upload panel available from the **Mod Manager** in the main menu.

<div align="center">
  <img width="960" src="images/upload.png" />
  <br><br>
</div>

**Notes:**  
* The **Name** field cannot be changed - it is read from and defined in the mod’s [[manifest file|Mod-directory-structure#manifest]].  
* The **Description** is also read from the manifest file, but it can be overwritten here (this does not modify the manifest file itself).  
* The **Thumbnail** is loaded from the `thumbnail.png` or `thumbnail.jpg` file located in the root of the mod’s directory. Its size must be below 1 MB.  
* If this is your first upload to Steam Workshop, you’ll be asked to accept its Terms of Service (a link is available at the bottom of the upload panel).

After uploading, a `workshop_data.json` file will be generated in your mod’s directory. It looks like this:

```json
{
  "ItemId": "3275060459",
  "Name": "Shanty Speaker",
  "Visibility": "Public",
  "UpdateDescription": false,
  "UpdateVisibility": false,
  "UpdatePreview": false,
  "Tags": []
}
```

As long as this file is present, the next time you upload the mod (for example, after making some changes), the upload panel will show additional checkboxes allowing you to control which elements - such as the description or visibility - should also be updated. For instance, if you have manually edited your mod’s description on Steam, you may not want to overwrite it during the next upload.

<div align="center">
  <img width="960" src="images/upload-2.png" />
  <br><br>
</div>

Checking the **Upload as new** toggle next to the **Upload** button will create a brand new mod on Steam Workshop.

---

## Uploading mods to mod.io

Mods can also be uploaded to our official mod.io page: [https://mod.io/g/timberborn](https://mod.io/g/timberborn). To do this, manually create an entry for your mod on the website and upload a ZIP file containing your mod.

---

<div align="center">

← [[Mod templates]] | [[Mod directory structure]] →

</div>