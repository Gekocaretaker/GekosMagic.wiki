Geko's Magic adds alchemy recipes through data packs, which allows users to customize their game.

## 1.1.0

Recipes on this version are stored in the recipes folder, just like vanilla recipes.

### Elixir
The first recipe is elixirs. This allows you to convert one elixir to another. Here is an example:

    {
        "type":"gekosmagic:elixir",
        "from":"gekosmagic:water",
        "essence":"gekosmagic:soul",
        "to":"gekosmagic:acrid"
    }

The _from_ and _to_ properties should be the identifier of an elixir. The _essence_ property should be the identifier of an essence.

### Item
The next recipe converts items while keeping the elixir component. Here is an example:

    {
        "type": "gekosmagic:item",
        "from": "gekosmagic:elixir",
        "essence": "gekosmagic:rage",
        "to": "gekosmagic:bland_elixir"
    }

The _from_ and _to_ properties should be item identifiers, with the items being able to have the elixir component.

### Basic
The third recipe type, this version replaces the custom recipe type with basic. This makes more sense since both this one and advanced allows for customization.

    {
        "type": "gekosmagic:basic_alchemy",
        "from": "gekosmagic:rank",
        "essence": "gekosmagic:sad",
        "to": {
            "custom_effects": [
                {
                    "id": "minecraft:unluck",
                    "show_icon": true,
                    "duration": 1200
                },
                {
                    "id": "minecraft:slowness",
                    "show_icon": true,
                    "amplifier":3,
                    "duration": 1200
                }
            ]
        },
        "translation": "this_is.bad"
    }

The _from_ property should be an elixir, and the _to_ property should be an elixir component. _translation_ should be a combination of lowercase letters, underscores, and periods. This will be used to create translation keys of _item.gekosmagic.\<elixir item id\>.custom.\<translation\>_. Since there are 8 elixir items, you will need to make 8 translation keys per translation.

### Advanced
The final recipe type, it converts a custom elixir to another custom elixir.

    {
        "type": "gekosmagic:advanced",
        "from": {
            "custom_effects": [
                {
                    "id": "minecraft:unluck",
                    "show_icon": true,
                    "duration": 1200
                },
                {
                    "id": "minecraft:slowness",
                    "show_icon": true,
                    "amplifier": 3,
                    "duration": 1200
                }
            ]
        },
        "essence": "gekosmagic:nether",
        "to": {
            "custom_effects": [
                {
                    "id": "minecraft:unluck",
                    "show_icon": true,
                    "duration": 2400
                },
                {
                    "id": "minecraft:slowness",
                    "show_icon": true,
                    "amplifier":3,
                    "duration": 2400
                }
            ]
        },
        "translation": "this_is.very_bad",
        "required_translation": "this_is.bad"
    }

Both the _from_ and _to_ properties should be elixir components. The _translation_ property works the same as the one in the basic recipe type. The required translation is the translation of the _from_ elixir. This way you can have multiple elixirs with the same contents that are used for different recipes.

## 1.0.1

The recipes are added in the path _data/\<namespace\>/alchemy/\<identifier\>.json_. This is fixed in 1.1.0.

The Elixir and Item recipes are the same as 1.1.0.

### Custom
Third is the custom recipe. This is probably the one of the two you will use the most if you are making a data pack.

    {
        "type": "gekosmagic:custom",
        "from": "gekosmagic:rank",
        "essence": "gekosmagic:sad",
        "to": {
            "custom_effects": [
                {
                    "id": "minecraft:unluck",
                    "show_icon": true,
                    "duration": 1200
                },
                {
                    "id": "minecraft:slowness",
                    "show_icon": true,
                    "amplifier":3,
                    "duration": 1200
                }
            ]
        }
    }

The _from_ property should be an elixir, and the _to_ property should be an elixir component. The only thing you really will need is to add effects in the array.

### Advanced
The final recipe type, it converts a custom elixir to another custom elixir.

    {
        "type": "gekosmagic:advanced",
        "from": {
            "custom_effects": [
                {
                    "id": "minecraft:unluck",
                    "show_icon": true,
                    "duration": 1200
                },
                {
                    "id": "minecraft:slowness",
                    "show_icon": true,
                    "amplifier": 3,
                    "duration": 1200
                }
            ]
        },
        "essence": "gekosmagic:nether",
        "to": {
            "custom_effects": [
                {
                    "id": "minecraft:unluck",
                    "show_icon": true,
                    "duration": 2400
                },
                {
                    "id": "minecraft:slowness",
                    "show_icon": true,
                    "amplifier":3,
                    "duration": 2400
                }
            ]
        }
    }

Both the _from_ and _to_ properties should be elixir components.