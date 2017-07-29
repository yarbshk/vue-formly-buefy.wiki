Welcome to the vue-formly-buefy wiki and right away to the cause!



## Basic usage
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

## The filling: Form controls
Check which Buefy features are accessible out of the box. **Pay attention** that ALL unsupported Buefy features you can realize via [custom Formly layouts](https://matt-sanders.gitbooks.io/vue-formly/content/v/2.0/how_to_use/advanced_form_layouts.html). 

All form controls marked with "*" sign can extend its functionality via Field wrapper.

### Autocomplete *
Extended input that provide suggestions while the user types. Custom data filter allowed.

#### Buefy features
Cover the following features:
- [x] Object array.
- [ ] Async with custom template.

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Autocomplete]()
- [Buefy docs - Autocomplete](https://buefy.github.io/#/documentation/autocomplete).

### Input *
Includes all [**HTML native input types**](https://developer.mozilla.org/en/docs/Web/HTML/Element/input#Form_<input>_types) + [**textarea**](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea) and its attributes.

#### Buefy features
Cover all of the following features:
- [x] Types & States.
- [x] Icons.
- [x] Validation.
- [x] Password.
- [x] Sizes.

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Input]()
- [Buefy docs - Input](https://buefy.github.io/#/documentation/input).

### Checkbox
#### Buefy features
Cover all of the following features:
- [x] Checkbox.
- [x] Checkbox Group (optionally wrap child elements by a custom tag, e.g. `<div class="field"></div>`).

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Checkbox]()
- [Buefy docs - Checkbox](https://buefy.github.io/#/documentation/checkbox).

### Radio
#### Buefy features
Cover all of the following features:
- [x] Radio (optionally wrap child elements by a custom tag, e.g. `<div class="field"></div>`).
- [x] Radio Button.
- [x] Radio Group.

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Radio]()
- [Buefy docs - Radio](https://buefy.github.io/#/documentation/radio).

### Select *
Render a options list or optgroup.

#### Buefy features
Cover all of the following features:
- [x] Icons.
- [x] Selection.
- [x] Sizes.

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Select]()
- [Buefy docs - Select](https://buefy.github.io/#/documentation/select).

### Switch
Switch between two opposing states.

#### Buefy features
Cover all of the following features:
- [x] Sizes.

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Switch]()
- [Buefy docs - Switch](https://buefy.github.io/#/documentation/switch).

## The filling: Wrappers
Wrappers are especially useful when you need to wrap some form controls too often. Be free to create own wrapper components to satisfy all of your project needs without excessive movements.

### Field
Extends functionality of the Select, Input and Autocomplete form components.

#### Buefy features
Cover the following features:
- [x] Addons.
- [ ] Groups.
- [ ] Combining addons and groups.

#### Reference
Find out more descriptive information:
- [vue-formly-buefy docs - Field]()
- [Buefy docs - Field](https://buefy.github.io/#/documentation/field).

## The filling: Plain controls
Designed for Field controls ([see example](https://github.com/yarbshk/vue-formly-buefy#examples)). Use it in simple cases only! It's recommend to create own component if you have a complex Field control (e.g. tricky dropdown or something similar) or build custom Formly layout.

#### Plain controls components
- Button.
- Dropdown.
- Span.