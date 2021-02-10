## Increase the Dodge skill
`Type: Pre-Prepare Item`
```js
if (args.item.type == "skill" && args.item.name == "Dodge")
{
   args.item.data.modifier.value += 10
}
```