Alert is a simple component to notify the user about a specific issue.

**Import:**
```js
import Alert from 'components/alert/alert'
```

**Usage:**
```jsx
<Alert type='error'> error message </Alert>
<Alert type='info'> information message </Alert>
<Alert type='warn'> warnning message </Alert>
<Alert type='success'> success message </Alert>
```

## Properties
```type='@string'``` - Specify the type of alerts

Possible values:

+ type='info' 
+ type='success'
+ type='warn'
+ type='error'


