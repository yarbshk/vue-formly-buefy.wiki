Welcome to the vue-formly-buefy wiki and right away to the cause!

## Introduction
The straightforward and intuitive understandable plugin's API allows you to get quick access to the wide specter of the Buefy opportunities and features. All what you need in most cases it just type several keywords for a form configuration. Even if you have conceived tricky things it's possible to implement it via [Formly custom layouts](https://matt-sanders.gitbooks.io/vue-formly/content/v/2.0/how_to_use/advanced_form_layouts.html). 

There are a few common features that help to quick and easily config your forms:
- **native attributes:** the standard configuration way;
- **custom attributes:** to config specific component features;
- **behavior management:** choose your own route;
- **events handling:** keep track of all the user actions.

There are the standard Buefy field wrapper (Field) out of the box. Moreover you can create your own one if you need! Are you intrigued? In that case, let's go!

## In-depth review
The functionality of the plugin conditionally can be divided on three parts:
1. **Form components** (Autocomplete, Checkbox, Input, Radio, Select and Switch). Everything is simple here, it's components which get user input or interact with one by using standard UI form elements.
2. **Field Wrappers** (Field). Components which wrap another components. Use it when you need to wrap the form components by a parent component with tricky opportunities too often. When the opportunities of the parent component are primitive it's recommended to use the standard wrapper (e.g. `{..., wrapper: '<div class="block"></div>',...}`).
3. **Plain controls** (Span, Button and Dropdown). This helper components are using as controls of a form field. To better understanding [see example](https://github.com/yarbshk/vue-formly-buefy#examples).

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