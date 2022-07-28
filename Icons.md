# Icons
Icons are the elements that are actually displayed on the screen next to the text. Icons are specified by an array of objects. Rather than being ORed like conditions, these are considered to be ANDed, where icons for the use key and the sneak key would both need to be pressed.
```
"icons": [
   {
      . . .
   }
]
```
The icons are specified by the `type` key to a namespaced value.

## List of icons:
* [`key`](#key)
* [`key_texture`](#key_texture)
* [`item`](#item)
* [`animated`](#animated)

### `key`
The `key` icon simply displays the given key. It can either be a hard-coded key code integer or a KeyMapping name string.

Components:
* `type`: Signifies the icon serializer. In this case `contextually:key`
* `key`: Either a valid string or an integer

Example:
```
"type": "contextually:key",
"key": 0
```
```
"type": "contextually:key",
"key": "key.attack"
```

Blank template:
```
"type": "contextually:key",
"key": 
```

### `key_texture`
The `key_texture` icon will display the associated texture with a valid namespaced texture found in `assets/contextually/textures/key`.

Components:
* `type`: Signifies the icon serializer. In this case `contextually:key_texture`
* `key_texture`: A valid namespaced texture string

Example:
```
"type": "contextually:key_texture",
"key_texture": "contextually:e_key"
```

Blank template:
```
"type": "contextually:key_texture",
"key_texture": ""
```

### `item`
The `item` icon will display the given item. **NOTE:** There may be an nbt key added so that an itemstack is displayed.

Components:
* `type`: Signifies the icon serializer. In this case `contextually:item`
* `item`: A valid namespaced item string

Example:
```
"type": "contextually:item",
"item": "minecraft:debug_stick"
```

Blank template:
```
"type": "contextually:item",
"item": ""
```

### `animated`
The `animated` icon will display multiple different icons over a span of time indicated by the `ticks` key.

Components:
* `type`: Signifies the icon serializer. In this case `contextually:item`
* `animated`: A json array of json objects.
  * `icon`: A json object that composes another icon
  * `ticks`: The number of render ticks. There are 20 ticks per frame thus 1 second == 20 ticks.

Example:
```
"type": "contextually:animated",
"animated": [
   {
      "icon": {
         "type": "contextually:item",
         "item": "minecraft:written_book"
      },
      "ticks": 40
   },
   {
      "icon": {
         "type": "contextually:item",
         "item": "minecraft:writable_book"
      },
      "ticks": 40
   }
]
```

Blank template:
```
"type": "contextually:animated",
"animated": [
   {
      "icon": {},
      "ticks": 
   }
]
```