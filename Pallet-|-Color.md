The Color component useful to document the hexadecimal keys and color variables, the Pallet component serve to organize and group Color components.

**Import:**
```js
import {Pallet, Color} from 'components/color/color'
```

**Usage**

```jsx
<Pallet title='Main pallet color'>
  <Color name="#33c5a0" var="$success-color" />
  <Color name="#2197cf" var="$info-color" />
  <Color name="#dc3030" var="$error-color" />
  <Color name="#333844" var="$main-color" />
</Pallet>
```

## Pallet properties
```title = @string``` - define the pallet title

```children = @Color``` - organize the Color components

## Color properties
```name = @hexcode``` - define the hexadecimal color that will appear in Color component.

```var = @string``` - define the variable name to a specific color.