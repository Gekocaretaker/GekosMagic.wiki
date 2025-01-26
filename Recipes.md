Geko's Magic adds alchemy recipes through data packs, which allows users to customize their game.

The recipes are added in the path _data/\<namespace\>/alchemy/\<identifier\>.json_. The reason for the recipes being out of the recipe folder is due to a skill issue on my end. I hope to possibly fix it in the future.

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