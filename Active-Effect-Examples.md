## Increase the Dodge skill
`Type: Pre-Prepare Item`
```js
if (args.item.type == "skill" && args.item.name == "Dodge")
{
   args.item.data.modifier.value += 10
}
```

## Crit on +6 SL
`Type: Roll Weapon Test`
```js
let sl = Number(args.result.SL)

if (sl >= 6)
{
   args.result.extra.critical = "Critical"
    args.result.extra.color_green = true
}
```