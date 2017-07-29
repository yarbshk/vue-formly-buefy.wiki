So let's try to build a simple login form. It will contain only two fields (email and password).

1. **Initialization.** Above all things put some properties into the $data option of a Vue component and initialize ones:
```javascript
{
  ...,
  data () {
    return {
      form: {},                  // Leave it empty. Used by Formly as storage to keep form state
      model: {                   // Set initial model values
        email: '',
        password: ''
      },
      fields: [
        {
          key: 'email',          // Same as model key
          type: 'input'          // Formly type provided by the vue-formly-buefy
        },
        {
          key: 'password',
          type: 'input'
        }
      ]
    }
  },
  ...
}
```
Hm-m, looks like the email and password fields are identical. Check the following step to shape the fields.

2. **Configuration.** All field configuration keeps in a `templateOptions` property. Standard HTML attributes allowed through a `properties` property (NOTE: All keys of the `properties` property should be in kebab kase):
```javascript
...
{
  key: 'email',
  type: 'input',
  templateOptions: {             // Configuration object of the email field
    properties: {                
      'placeholder': 'Email',    // Set native input attribute
      'type': 'email'            // Enable HTML5 email validation
    }
  }
},
{
  key: 'password',
  type: 'input',
  templateOptions: {             // Configuration object of the password field
    properties: {
      'placeholder': 'Password',
      'type': 'password'         // Hide symbols (e.g. `********`)
    }
  }
}
...
```
3. **Advanced features.** You can set a custom event handler by help of `events` property:
```javascript
...
{
  key: 'email',
  type: 'input',
  templateOptions: {
    properties: {                
      'placeholder': 'Email',
      'type': 'email'            
    },
    events: {                    // Events handlers keeper
      change (value, event) {
        console.log('New value is: ' + value)
      }
    }
  }
}
...
```
NOTE: Now event handlers of the `events` property are somewhat stupid. It'll be improved in future releases.
