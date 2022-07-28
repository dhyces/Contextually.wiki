# Conditions
Conditions are what define special attributes to a key hint (aka context), allowing it to be more focused. Conditions are specified in an array of objects, like so
```
"conditions": [
   {
      . . .
   }
]
```
Each object defined within "conditions" is considered to be in an ORed relationship to each other.

A condition is specified by a key-value mapping of `"condition"` to a namespaced string. For example, the `and` condition would be specified with `"condition": "contextually:and"`. Our conditions now looks like this
```
"conditions": [
   {
      "condition": "contextually:and",
      . . .
   }
]
```
## List of conditions
* [`and`](#the-and-condition)
* [`or`](#the-or-condition)
* [`not`](#the-not-condition)
* [`player_held_item`](#the-player_held_item-condition)
* [`held_key`](#the-held_key-condition)
* [`target_held_item`](#the-target_held_item-condition)
* [`villager_profession`](#the-villager_profession-condition)

### The `and` condition
The `and` condition does exactly what you would expect. It ANDs two conditions together. These conditions are defined in `"argument1"` and `"argument2"`, which are both mapped to objects.

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:and`.
* `argument1`: The first condition to evaluate.
* `argument2`: The second condition to evaluate.

Example:
```
"condition": "contextually:and",
"argument1": {
   "condition": "contextually:player_held_item",
   "item": "minecraft:stick"
},
"argument2": {
   "condition": "contextually:key_held",
   "key": "key.sneak"
}
```
Blank template:
```
"condition": "contextually:and",
"argument1": {},
"argument2": {}
```

### The `or` condition
The `or` condition ORs two conditions together. The conditions are defined exactly as in `and`.

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:or`.
* `argument1`: The first condition to evaluate.
* `argument2`: The second condition to evaluate.

Example:
```
"condition": "contextually:or",
"argument1": {
   "condition": "contextually:player_held_item",
   "item": "minecraft:stick"
},
"argument2": {
   "condition": "contextually:key_held",
   "key": "key.sneak"
}
```
Blank template:
```
"condition": "contextually:or",
"argument1": {},
"argument2": {}
```

### The `not` condition
The `not` condition will logically NOT the given condition. This is a bit different compared to the logical conditions above, where the condition is defined in the value of the "not" key.

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:not`.
* `not`: The condition to evaluate the opposite of.

Example:
```
"condition": "contextually:not",
"not": {
   "condition": "contextually:player_held_item",
   "item": "minecraft:stick"
}
```
Blank template:
```
"condition": "contextually:not",
"not": {}
```

### The `player_held_item` condition
The `player_held_item` condition is useful when you have certain blocks that only work with certain items and you don't want to bog the player down with another key hint or don't want the player to know by default. It's also useful if the nbt of the item determines if it can be used in some way and you want to let the player know once it can be used. There are quite a few elements in this condition, see Components below.

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:player_held_item`.
* `hand`: The hand to compare the data against. (Optional: if omitted will compare against both hands)
* `item`: The namespaced item to compare against the player's held item. (Semi-optional: item and/or nbt must be defined)
* `nbt`: The NBT data to compare against the player's held item. Can be either a string or an object. (Semi-optional: item and/or nbt must be defined)

Example:
```
"condition": "contextually:player_held_item",
"hand": "mainhand",
"item": "minecraft:stick",
"nbt": {
   "Damage": 59
}
```
Blank template:
```
"condition": "contextually:player_held_item",
"item": "",
"nbt": "",
"hand": ""
```

### The `held_key` condition
The `held_key` condition is useful for specifying certain actions only when pressing a certain key. The key can be defined with a KeyMapping name, such as "key.use". KeyMapping names can be found in the lang file, i.e. `assets/minecraft/lang/en_us.json`. They are prefixed with `key` and end when `key.categories` start being defined. The key can also be an integer value standing for the key code.

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:held_key`.
* `key`: Either a string of a KeyMapping name or an integer representing the key code.

Example:
```
"condition": "contextually:held_key",
"key": "key.sneak"
```
Blank template:
```
"condition": "contextually:held_key",
"key": 
```

### The `target_held_item` condition
The `target_held_item` condition is helpful when an action is only possible if the targeted entity is holding something. See Components for further definition of all elements.

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:target_held_item`.
* `hand`: The hand to compare the data against. (Optional: if omitted will compare against both hands)
* `item`: The namespaced item to compare against the target's held item. (Semi-optional: item and/or nbt must be defined)
* `nbt`: The NBT data to compare against the target's held item. Can be either a string or an object. (Semi-optional: item and/or nbt must be defined)

Example:
```
"condition": "contextually:target_held_item",
"hand": "mainhand",
"item": "minecraft:stick",
"nbt": {
   "Damage": 59
}
```
Blank template:
```
"condition": "contextually:target_held_item",
"item": "",
"nbt": "",
"hand": ""
```

### The `villager_profession` condition
The `villager_profession` condition is useful for defining certain actions only on certain villagers. For example, I used the not condition and this condition to show a key hint for trading when the profession wasn't "none".

Components:
* `condition`: The base for every condition. This is what defines the serializer used for a condition. Here we use `contextually:villager_profession`
* `profession`: The namespaced id of the profession.

Example:
```
"condition": "contextually:villager_profession",
"profession": "minecraft:farmer"
```
Blank template:
```
"condition": "contextually:villager_profession",
"profession": ""
```