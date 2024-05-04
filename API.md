# Getting Started

When setting up compatibility with Mod Menu, you'll most likely want to use it in your development environment. To do so, add the [Terraformers Maven repository](https://maven.terraformersmc.com/releases/com/terraformersmc/modmenu/) to your `build.gradle` and specify a dependency on Mod Menu:

```gradle
repositories {
	maven {
		name = "Terraformers"
		url = "https://maven.terraformersmc.com/"
	}
}

dependencies {
	modImplementation("com.terraformersmc:modmenu:${project.modmenu_version}")
}
```

You can add a line to your `gradle.properties` file to declare which version of Mod Menu you would like to use. You can get a version number from [Modrinth](https://modrinth.com/mod/modmenu/versions). For example, to use version 9.0.0, you can add:

```properties
modmenu_version=9.0.0
```

Once that setup has been done, you should be able to start the client, and if everything is working, you'll see the mods button on the title screen. Next, you can continue with adding metadata with the [JSON API](#json-api) or implementing support with the [Java API](#java-api).

# JSON API
Most of Mod Menu's configuration for your mod can be done purely in JSON in your fabric.mod.json.

## Metadata
Below is a list of supported metadata from the Fabric Loader metadata spec

### Icon <img align="right" height="100" src="https://i.imgur.com/8hJyNYM.png"> 
The icon shown in the Mods screen comes from the icon specified in your fabric.mod.json [(as per the spec, it must be square)](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec).
### Name
The mod's name is displayed.
### Mod ID <img align="right" height="100" src="https://i.imgur.com/efY1Ah0.png">
The mod id is displayed when hovering over the mod name on the right panel.
### Description
The mod's description is displayed [(as per the spec)](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec).
### Version
The mod's version is displayed [(as per the spec)](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec).
### Authors
The mod's authors are displayed [(as per the spec)](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec).
### Contact <img align="right" width="600" src="https://i.imgur.com/KznMVVD.png">
The mod's "homepage" and "issues" contact links are linked to from the buttons on the right panel [(as per the spec)](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec).

## Custom Mod Menu Metadata
To use the custom Mod Menu metadata API, include a `modmenu` JSON object within the `custom` object in your `fabric.mod.json`.

Example: (everything here is explained below)

```jsonld
"custom": {
    "modmenu": {
        "links": {
            "modmenu.discord": "https://discord.gg/jEGF5fb"
        },
        "badges": [ "library", "deprecated" ],
        "parent": {
            "id": "example-api",
            "name": "Example API",
            "description": "Modular example library",
            "icon": "assets/example-api-module-v1/parent_icon.png",
            "badges": [ "library" ]
        },
        "update_checker": true
    }
}
```

### Links
The `links` object allows mod authors to add custom hyperlinks to the end of their description. If you specify a `sources` contact in the official `fabric.mod.json` metadata, it will also be included in the links section.

Any key in the `links` object will be included in the links section, with the key being used as a translation key. For example, `"modmenu.discord": "https://discord.gg/jEGF5fb"` will show a link with the text 'Discord' that will allow the user to navigate to `https://discord.gg/jEGF5fb` when clicked.

Mod Menu provides several default translations that can be used for links. A full list can be seen [here](https://github.com/TerraformersMC/ModMenu/blob/main/src/main/resources/assets/modmenu/lang/en_us.json); all default link translation keys take the form `modmenu.<type>`.

You can also provide your own translations if you would like to add custom links. Make sure to use ***your own namespace*** (as opposed to `modmenu`) for any custom keys.

### Badges
There are two badges that you can give to your mod.
- `library`
    - The library badge is meant to be assigned to mods that should be transparent to the end user, unless they un-hide them.
    - <img height="100" src="https://i.imgur.com/J1n3w2c.png">
- `deprecated`
    - The deprecated badge is meant to be assigned to mods that exist purely for legacy reasons, such as an old API module or such.
    - <img height="100" src="https://i.imgur.com/3eGI1Ky.png">


```json
"custom": {
    "modmenu": {
        "badges": [ "library", "deprecated" ]
    }
}
```

There are more badges, such as the Client badge, but this is automatically determined by the environment defined in the official `fabric.mod.json` metadata. Only the ones above can be manually assigned in the `badges` array.

## Parents
<img align="right" width="400" src="https://i.imgur.com/ZutCprf.png">

Mod parenting is used to display a mod as a child of another one. This is meant to be used for mods divided into different modules. The following element in a fabric.mod.json will define the mod as a child of the mod 'flamingo': 

```json
"custom": {
    "modmenu": {
        "parent": "flamingo"
    }
}
```

However, what if you want to group mods under a parent, but the parent isn't a real mod? You can do that too. In the example below, a mod is defining metadata for a parent. Make sure that this metadata is included in all of the children that use the fake/dummy parent.


```json
"custom": {
    "modmenu": {
        "parent": {
            "id": "this-mod-isnt-real",
            "name": "Fake Mod",
            "description": "Do cool stuff with this fake mod",
            "icon": "assets/real-mod/fake-mod-icon.png",
            "badges": [ "library" ]
        }
    }
}
```

Dummy parent mods only support the following metadata:
- `id` (String)
- `name` (String)
- `description` (String)
- `icon` (String)
- `badges` (Array of Strings)

## Update checker
By default, Mod Menu's update checker will use the hash of your mod's jar to lookup the latest version on Modrinth. If it finds a matching project, it will check for the latest version that supports your mod loader and Minecraft version, and if it has a different hash from your existing file, it will prompt the user that there is an update available.

You can disable the update checker by setting `update_checker` to false in your Mod Menu metadata as so:

```json
"custom": {
    "modmenu": {
        "update_checker": false
    }
}
```

## Translatable Metadata

### Names
You can translate mod names simply by providing a localization for the key: `modmenu.nameTranslation.<modid>`

Example:

In en_pt.json (Pirate Speak):
```json
"modmenu.nameTranslation.modmenu": "Menu o' mods!"
```

### Descriptions
You can translate mod descriptions simply by providing a localization for the key: `modmenu.descriptionTranslation.<modid>`

Example:

In en_pt.json (Pirate Speak):
```json
"modmenu.descriptionTranslation.modmenu": "Menu o' mods ye installed matey!"
```

### Summaries
You can also independently provide translations for just the summary of your mod. This is the part that is displayed in the list on the left side, as opposed to the description which is displayed in a scrollable panel on the right side. By default, the summary is the same as the description.

Using a similar format to the descriptions, you can provide a localization of this key: `modmenu.summaryTranslation.<modid>`

# Java API
For other things, Mod Menu also has a Java API for mods to configure more advanced things. 

To use the API, implement the ModMenuApi interface on a class and add that as an entry point of type "modmenu" in your fabric.mod.json as such:
```json
"entrypoints": {
    "modmenu": [ "com.example.mod.ExampleModMenuApiImpl" ]
}
```

## Mod Config Screens
Mods can provide a Screen factory to provide a custom config screen to open with the config button. Implement the `getModConfigScreenFactory` method in your API implementation to do this.

The intended use case for this is for mods to provide their own config screens. The mod id of the config screen is automagically determined by the source mod container that the entrypoint originated from.

## Provided Config Screens
Mods can provide Screen factories to provide a custom config screens to open with the config buttons for other mods as well. Implement the `getProvidedConfigScreenFactories` method in your API implementation for this.

The intended use case for this is for a mod like Cloth Config to provide config screens for mods that use its API.

## Modpack Badges

> [!NOTE]
> This API is new to Mod Menu 4.1.0 and later. Setting your dependency on Mod Menu to `>=4.1.0` is recommended when using this feature!

Mods can give other mods the 'modpack' badge by implementing the `attachModpackBadges` method, such as through the following:

```java
@Override
public void attachModpackBadges(Consumer<String> consumer) {
	consumer.accept("modmenu"); // Indicates that 'modmenu' is part of the modpack
}
```

Note that 'internal' mods such as Minecraft itself and the mod loader cannot be given the modpack badge, as they are not distributed within a typical modpack.

## Static Helper Methods
ModMenuApi also offers a few helper methods for mods that want to work with Mod Menu better.

### Creating a Mods screen instance
You can call this method to get an instance of the Mods screen:

`Screen createModsScreen(Screen previous)`

### Creating a Mods button Text
You can call this method to get the Text that would be displayed on a Mod Menu Mods button:

`Text createModsButtonText()`