# Specifying colours

Colour arrays should always be placed in square brackets, with each item seperated by a comma. e.g.

```javascript
colours: ["red", "blue", "yellow", "green", "LemonChiffon", "#003333", "hsl(300, 100%, 50%)", "magenta", "rgb(128, 255, 255)"],
```

The values in this array can be specified as any combination of:

- Colour names (e.g. `"LemonChiffon"`),
- Hex values (e.g. `"#003333"`),
- RGB values (e.g. `"rgb(128, 255, 255)"`),
- HSL values (e.g. `"hsl(300, 100%, 50%)"`)

Named colours are limited to [these 140 names](https://www.w3schools.com/colors/colors_names.asp) but more potential colours can be generated in Hex, RBG, or HSL using a [colour picker](https://www.w3schools.com/colors/colors_picker.asp).
