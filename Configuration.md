# Custom Templates
To add a custom world template to the world menu, you need a few things.

First, you need to have a world you wish to use as the template and
must place it into the presets folder("plugins/PlayerHousing/presets/MyWorld")

Next, you must configure the template in the config.yml

```
worlds:
  preset-example:         # template id | This can't have spaces
    void: true            # Should this template use a void generator
    folder: MyWorld       # Name of the template folder("plugins/PlayerHousing/presets/MyWorld")
    name: Tier 1          # Name that appears in the worlds menu
    icon: GRASS_BLOCK     # The icon of the template
    description:          # The Lore displayed in the worlds menu
    - Small island
```

## Notes
If the folder for the template is not found then it will just
create a empty void world.