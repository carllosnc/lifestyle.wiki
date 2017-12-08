Example component show the visual implementation and the code of a element.

**Import**
```js
import Example from 'components/example/example'
```

**Usage**
```jsx
const select = `
<select id='select' class='form-select'>
  <option value='first'>first</option>
  <option value='second'>second</option>
  <option value='thrid'>thrid</option>
  <option value='fourty'>fourty</option>
</select>
`
<Example title='select example' code={select} />
```

## Example properties

```title = @string``` - define the Example title

```code = @javascript-template-string``` - define the Example content 