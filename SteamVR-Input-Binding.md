Coming Soon / WIP

- [SteamVR Input Binidng](#steamvr-input-binidng)
  - [Info](#info)
  - [Create Bindings for Unity](#create-bindings-for-unity)
  - [Create Bindings for Unreal](#create-bindings-for-unreal)
  - [Create Custom Bindings](#create-custom-bindings)
  - [Manually Edit Bindings](#manually-edit-bindings)
  - [Manually Add Bindings](#manually-add-bindings)


# SteamVR Input Binidng

## Info
Explain Input Bindings, files/location, links, input priority

## Create Bindings for Unity
[SteamVR Tutorial](https://valvesoftware.github.io/steamvr_unity_plugin/tutorials/SteamVR-Input.html)

## Create Bindings for Unreal

## Create Custom Bindings
todo: add instructions and screenshots from steamvr binding editor

## Manually Edit Bindings
Warning: Be very careful with syntax when manually editing bindings!

## Manually Add Bindings
Warning: Be very careful with syntax when manually editing bindings!

* Copy bindings file (ex. "bindings_vive_controller.json")
* Rename bindings file (ex "bindings_vive_cosmos_controller.json")
* Edit actions.json (add "controller_type" & "binding_url")

```json
    {
      "controller_type": "vive_cosmos_controller",
      "binding_url": "bindings_vive_cosmos_controller.json"
    },
```

* Test bindings
* Upload builds to stores