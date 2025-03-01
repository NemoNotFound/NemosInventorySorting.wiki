# Structure
The configs are stored in a JSON file under 'configs/nemos-inventory-sorting'. <br>
There, you'll find a list of configs structured as follows:

```
[
  {
    "componentName": "sort_alphabetically_container", 
    "isEnabled": true,
    "xOffset": 40,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  ...
]
```

## Config Fields
- **componentName**
  - Specifies which component should be configured.
  - If the name doesn't match any pre-configured name, the config will be ignored.
- **isEnabled**
  - Determines whether the component is enabled (visible) or not.
- **xOffset**
  - Sets the X offset, starting from the right side.
- **yOffset**
  - Sets the > offset, starting from the top.
- **width**
  - Defines the component's width.
- **height**
  - Defines the component's height.
- **comment**
  - Says hello, world! (:
<br><br>


# Default Config

```
[
  {
    "componentName": "sort_alphabetically_container",
    "isEnabled": true,
    "xOffset": 40,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_descending_container",
    "isEnabled": true,
    "xOffset": 22,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_same_container",
    "isEnabled": true,
    "xOffset": 58,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_all_container",
    "isEnabled": true,
    "xOffset": 76,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "drop_all_container",
    "isEnabled": true,
    "xOffset": 94,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_container_inventory",
    "isEnabled": true,
    "xOffset": 40,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_descending_container_inventory",
    "isEnabled": true,
    "xOffset": 22,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_same_container_inventory",
    "isEnabled": true,
    "xOffset": 58,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_all_container_inventory",
    "isEnabled": true,
    "xOffset": 76,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "drop_all_container_inventory",
    "isEnabled": true,
    "xOffset": 94,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_inventory",
    "isEnabled": true,
    "xOffset": 33,
    "yOffset": 65,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_descending_inventory",
    "isEnabled": true,
    "xOffset": 18,
    "yOffset": 65,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "drop_all_inventory",
    "isEnabled": true,
    "xOffset": 48,
    "yOffset": 65,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "item_filter",
    "isEnabled": true,
    "xOffset": 89,
    "yOffset": -16,
    "width": 84,
    "height": 15
  }
]
```