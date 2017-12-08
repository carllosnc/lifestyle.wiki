CodeBlock is useful to document a piece of code(css, html, js) with identation and syntax highlight, CodeLine works simirarly for inline code.

**Import:**

```js
import {CodeBlock, CodeLine} from 'components/code/code' 
```

**Usage:**

```jsx
<CodeBlock title='javascript example'>
  {`console.log.('hello world')`}
</CodeBlock>

<div> 
 this is a CodeLine example <CodeLine> npm install && npm start </CodeLine>
</div>
```
## CodeBlock properties

```title = @string``` - define the CodeBlock title

```children = @javascript-template-string``` - define the CodeBlock content

## CodeLine properties

```children = @string``` - define the CodeLine title