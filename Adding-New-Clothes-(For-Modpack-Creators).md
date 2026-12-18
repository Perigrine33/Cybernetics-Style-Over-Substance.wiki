Style Over Substance lets you create custom clothing for Minecraft 1.21.1. A datapack recipe gives the garment its name, Curios slot, mod slot capacity, and optional bonuses. A resource pack supplies its worn textures and inventory icon. Each garment uses the existing `styleoversubstance:custom_clothing` item with its own item components.

## 1. Set up the folders

Create an `example_project` folder in the world's `datapacks` directory. For the visuals, create a second `example_project` folder in the client's `resourcepacks` directory.

```text
<world>/datapacks/example_project/
├── pack.mcmeta
└── data/example_project/recipe/
    └── reinforced_jacket.json

resourcepacks/example_project/
├── pack.mcmeta
└── assets/
    ├── styleoversubstance/models/item/custom_clothing.json
    └── example_project/
        ├── models/item/reinforced_jacket.json
        ├── textures/item/reinforced_jacket.png
        └── textures/entity/overlays/reinforced_jacket.png
```

Save this as `pack.mcmeta` in the datapack folder.

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Example Project clothing"
  }
}
```

Save this as `pack.mcmeta` in the resource pack folder.

```json
{
  "pack": {
    "pack_format": 34,
    "description": "Example Project clothing textures"
  }
}
```

## 2. Define a garment and its crafting recipe

Save this recipe as `data/example_project/recipe/reinforced_jacket.json`. Its recipe ID is `example_project:reinforced_jacket`.

```json
{
  "type": "styleoversubstance:garment_table",
  "key": {
    "F": { "item": "styleoversubstance:basic_fabric" }
  },
  "pattern": [
    " FFF ",
    "FFFFF",
    "FFFFF",
    " F F ",
    "     "
  ],
  "result": {
    "id": "styleoversubstance:custom_clothing",
    "count": 1,
    "components": {
      "minecraft:custom_name": "{\"text\":\"Reinforced Jacket\"}",
      "minecraft:custom_model_data": 42001,
      "styleoversubstance:clothing": {
        "slot": "back",
        "mod_slots": 2,
        "wide_overlay": "example_project:textures/entity/overlays/reinforced_jacket.png"
      },
      "curios:attribute_modifiers": {
        "modifiers": [
          {
            "type": "minecraft:generic.armor",
            "id": "example_project:reinforced_jacket_armor",
            "amount": 2.0,
            "operation": "add_value",
            "slot": "back"
          }
        ]
      }
    }
  }
}
```

All Garment Table recipes are shaped and support a crafting grid of up to **5×5**. The `key` defines which ingredient each character represents, while the `pattern` determines where those ingredients must be placed. Each string represents one row, and spaces represent empty slots. All rows must have the same length. This example requires 15 Basic Fabric. Thread is supplied separately through the Garment Table's designated thread slot.

`result.id` is the registered item that carries custom clothing. The entries under `result.components` give the crafted copy its name, wearable slot, mod slot capacity, overlay, and armor bonus.

The `styleoversubstance:clothing` component requires a `slot`. Supported slots are `head`, `necklace`, `back`, `body`, `pants`, `feet`, `hands`, `bracelet`, `ring`, `belt`, `charm`, `bundle`, and `quiver`. Use `back` for a jacket or coat and `body` for a shirt or bodysuit. The player needs the corresponding Curios slot.

The optional `mod_slots` field determines how many clothing modules can be installed on the garment. It accepts an integer between `0` and `4` and defaults to `4` when omitted. Setting it to `0` prevents module installation entirely. If the number of occupied module slots exceeds the garment's limit, the Garment Table will produce no output. This example allows up to **2 clothing modules**.

The example adds **+2 armor** when the jacket is worn in the functional back slot. Match the modifier's `slot` to the garment's slot and use a unique namespaced `id` for each bonus that should stack. Omit `curios:attribute_modifiers` when the garment has no bonuses. The name, model number, and overlay fields are optional.

To adapt this recipe for another garment, use its own crafting pattern, ingredients, and components. Keep `minecraft:custom_model_data` directly under `result.components`, alongside `styleoversubstance:clothing`, and match its value to the corresponding inventory model override.

## 3. Draw the worn overlay

Draw a transparent 64×64 PNG using the Minecraft player skin layout. Paint the jacket across the torso and arms, leaving other areas transparent. Save it at `assets/example_project/textures/entity/overlays/reinforced_jacket.png`. Overlay references include both `textures/` and `.png`.

For tailored slim-model artwork, add `slim_overlay` alongside `wide_overlay` and point it to a second PNG. If only one of the configured textures is available, both models use it. For a bracelet that should show over jacket sleeves, set `"over_jacket": true` in the clothing component.

## 4. Set the inventory icon

Save a transparent PNG, usually 16×16 pixels, at `assets/example_project/textures/item/reinforced_jacket.png`. Create `assets/example_project/models/item/reinforced_jacket.json` with this model.

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "example_project:item/reinforced_jacket"
  }
}
```

Create `assets/styleoversubstance/models/item/custom_clothing.json` to map the recipe's `minecraft:custom_model_data` value to your item model. Keep the default fabric texture for garments without an override.

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "styleoversubstance:item/basic_fabric"
  },
  "overrides": [
    {
      "predicate": { "custom_model_data": 42001 },
      "model": "example_project:item/reinforced_jacket"
    }
  ]
}
```

Give each custom icon a unique positive model number and list the overrides in ascending order. If multiple resource packs supply `custom_clothing.json`, merge their overrides into the highest-priority pack.