## Overview
The plugin consists from the following conditional parts:
1. **Form Components** (Autocomplete, Checkbox, Input, Radio, Select and Switch). Everything is simple here, it's components which get user input or interact with one by using standard UI form elements.
2. **Field Wrappers** (Field). Components which wrap another components. Use it when you need to wrap the form components by a parent component with tricky opportunities too often. When the opportunities of the parent component are primitive it's recommended to use the standard wrapper (e.g. `{..., wrapper: '<div class="block"></div>',...}`).
3. **Plain Controls** (Span, Button and Dropdown). It's used as controls of the form components. To better understanding [see example](https://github.com/yarbshk/vue-formly-buefy#examples).

It's necessary to **understand the purpose** of the foregoing parts to be able to quick setup a form.

## Getting started
The plugin's API are so simple therefore it's easy to use. To configure a form first of all it's need to config the fields. It should be done with a configuration object for each field:
```javascript
...
fields: [
  {
    key: 'email',
    type: 'input',
    required: true,
    wrapper: '<div class="block"></div>',
    templateOptions: {
      // Any template configuration properties
    }
  }
]
```

Whole configuration of the plugin contains in the `templateOptions` property:
```javascript
...
fields: [
  {
    ...
    templateOptions: {
      // The plugin configuration should be here
    }
  }
]
```
The configuration of **the plugin has hierarchical structure**:
- form components can contain configuration of the field wrappers
- field wrappers can contain configuration of the plain controls

Look below for detailed description of configuration for each component.

### 1. Form Components
Configuration of a **form component** contains in the root of the `templateOptions` property:
```javascript
...
fields: [
  {
    ...
    templateOptions: {
      // Configuration of the form component should be here
    }
  }
]
```

### 2. Field Wrappers
Configuration of a **field wrapper** contains in the root of a form component configuration:
```javascript
...
fields: [
  {
    ...
    templateOptions: {
      ...
      wrapper: {
        // Configuration of the field wrapper should be here        
      }
    }
  }
]
```

### 3. Plain Controls
Configuration of a **plain control** contains in the `controls` property of the field wrapper configuration:
```javascript
...
fields: [
  {
    ...
    templateOptions: {
      ...
      wrapper: {
        controls: [
          // Configuration of the plain control should be here
        ]
      }
    }
  }
]
```

### What's next?
You already know **where** configuration properties should contain. The following step is to explore each plugin component to learn **what** things may contain the configuration object to be able to properly config a form.

## 1. Form Components
### Autocomplete
#### Supported Buefy features
- [x] Object array.
- [ ] Async with custom template.

#### Formly types
- `autocomplete`
- `autocomplete-with-field`

#### API structure
- data: `Array<string|object>`
- properties: `Object`
- events: `Object<function>`

#### Reference
- [Basic example](https://yarbshk.github.io/vue-formly-buefy-examples/#autocomplete)
- [Buefy docs - Autocomplete](https://buefy.github.io/#/documentation/autocomplete)

***

### Checkbox
#### Supported Buefy features
- [x] Checkbox.
- [x] Checkbox Group (optionally wrap child elements by a custom tag, e.g. `<div class="field"></div>`).

#### Formly types
- `checkbox`
- `checkbox-group`

#### API structure (`checkbox`)
- label: `String`
- properties: `Object`
- events: `Object<function>`

#### API structure (`checkbox-group`)
- options: `Array<string|object>`
- childWrapper: `String`
- properties: `Object`
- events: `Object<function>`

#### Reference
- [Basic example](https://yarbshk.github.io/vue-formly-buefy-examples/#checkbox)
- [Buefy docs - Checkbox](https://buefy.github.io/#/documentation/checkbox)

***

### Input
#### Supported Buefy features
- [x] Types & States.
- [x] Icons.
- [x] Validation.
- [x] Password.
- [x] Sizes.

#### Formly types
- `input`
- `input-with-field`

#### API structure
- properties: `Object`
- events: `Object<function>`

#### Reference
- [Basic example](https://yarbshk.github.io/vue-formly-buefy-examples/#input)
- [Buefy docs - Input](https://buefy.github.io/#/documentation/input)

***

### Radio
#### Supported Buefy features
- [x] Radio (optionally wrap child elements by a custom tag, e.g. `<div class="field"></div>`)
- [x] Radio Button
- [x] Radio Group

#### Formly types
- `radio`
- `radio-button`

#### API structure (`radio`)
- options: `Array<string|object>`
- childWrapper: `String`
- properties: `Object`
- events: `Object<function>`

#### API structure (`radio-button`)
- options: `Array<string|object>`
- properties: `Object`
- events: `Object<function>`

#### Reference
- [Basic example](https://yarbshk.github.io/vue-formly-buefy-examples/#radio)
- [Buefy docs - Radio](https://buefy.github.io/#/documentation/radio)

***

### Select
#### Supported Buefy features
- [x] Icons
- [x] Selection
- [x] Sizes

#### Formly types
- `select`
- `select-with-field`

#### API structure
- options: `Array<string|object>`
- properties: `Object`
- events: `Object<function>`

#### Reference
- [Basic example](https://yarbshk.github.io/vue-formly-buefy-examples/#select)
- [Buefy docs - Select](https://buefy.github.io/#/documentation/select)

***

### Switch
#### Supported Buefy features
- [x] Sizes

#### Formly types
- `switch`

#### API structure
- label: `String`
- properties: `Object`
- events: `Object<function>`

#### Reference
- [Basic example](https://yarbshk.github.io/vue-formly-buefy-examples/#switch)
- [Buefy docs - Switch](https://buefy.github.io/#/documentation/switch)