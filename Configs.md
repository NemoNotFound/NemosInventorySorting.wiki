# Structure
The configs are stored in a JSON file under 'configs/nemos-inventory-sorting'. <br>
There, you'll find a list of configs structured as follows:

```
[
  {
    "componentName": "drop_all_container",
    "isEnabled": true,
    "xOffset": 82,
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
  - Sets the X offset, starting from the left side.
- **yOffset**
  - Sets the Y offset, starting from the top.
- **width**
  - Defines the component's width.
- **height**
  - Defines the component's height.
<br><br>


# Default Config

```
[
  {
    "componentName": "drop_all_container",
    "isEnabled": true,
    "xOffset": 82,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_all_container",
    "isEnabled": true,
    "xOffset": 100,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_same_container",
    "isEnabled": true,
    "xOffset": 118,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_container",
    "isEnabled": true,
    "xOffset": 136,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_descending_container",
    "isEnabled": true,
    "xOffset": 154,
    "yOffset": 5,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "drop_all_container_inventory",
    "isEnabled": true,
    "xOffset": 82,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_all_container_inventory",
    "isEnabled": true,
    "xOffset": 100,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "move_same_container_inventory",
    "isEnabled": true,
    "xOffset": 118,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_container_inventory",
    "isEnabled": true,
    "xOffset": 136,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_descending_container_inventory",
    "isEnabled": true,
    "xOffset": 154,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "drop_all_inventory",
    "isEnabled": true,
    "xOffset": 127,
    "yOffset": 65,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_inventory",
    "isEnabled": true,
    "xOffset": 142,
    "yOffset": 65,
    "width": 11,
    "height": 11
  },
  {
    "componentName": "sort_alphabetically_descending_inventory",
    "isEnabled": true,
    "xOffset": 157,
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