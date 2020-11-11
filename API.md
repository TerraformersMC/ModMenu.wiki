#### Mod Menu is on maven at: https://maven.fabricmc.net/io/github/prospector/modmenu/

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

## Badges 
### Library badge <img align="right" height="100" src="https://i.imgur.com/J1n3w2c.png"> 
To get a "Library" badge are defined as custom objects in your fabric.mod.json as such:
```json
"custom": {
    "modmenu:api": true
}
```
### Client <img align="right" height="100" src="https://i.imgur.com/Qrzz2JN.png"> 
The Client badge is used for client-side only mods. This is detected using your mod's "environment" metadata.

The client-side only badge can be manually overriden regardless of the mod's "environment" metadata with a custom object in your fabric.mod.json:
```json
"custom": {
    "modmenu:clientsideOnly": true
}
```
A mod that uses the override unnecessarily (ie. when 
### Minecraft <img align="right" height="100" src="https://i.imgur.com/s96ZvcQ.png"> 
The Minecraft badge is only used on a mod with the mod id "minecraft"

## Parents
<img align="right" width="400" src="https://i.imgur.com/ZutCprf.png">

Mod parenting is used to display a mod as a child of another one. This is meant to be used for mods divided into different modules. The following element in a fabric.mod.json will define the mod as a child of the mod 'flamingo': 

```json
"custom": {
    "modmenu:parent": "flamingo"
}
```

**Do note, the parent mod id *must* be a real and loaded mod.**

# Java API
For other things, Mod Menu also has a Java API for mods to configure more advanced things. 

To use the API, implement the ModMenuApi interface on a class and add that as an entry point of type "modmenu" in your fabric.mod.json as such:
```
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