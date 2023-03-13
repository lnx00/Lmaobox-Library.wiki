### LNXlib.Utils.KeyValues

Easily serialize tables into KeyValue strings

## Functions

- `.Serialize(name, data)` Serializes the given `data` table.

## Examples

```lua
local kv = KeyValues.Serialize("VertexLitGeneric", {
  ["$basetexture"] = "vgui/white_additive"
  ["$selfillum"] = 1
})
```
will result in:
```
"VertexLitGeneric" {
  "$basetexture" "vgui/white_additive"
  "$selfillum" "1"
}
```