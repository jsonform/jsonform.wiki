**This documentation is work in progress and very incomplete for the time being. Please check the [JSON Form Reference](http://developer.joshfire.com/doc/dev/ref/jsonform) in the meantime.**

# Overview
The JSON Form library is a JavaScript client-side library that takes a structured data model defined using [JSON Schema](http://json-schema.org/) as input and returns a [Bootstrap](http://twitter.github.com/bootstrap/)-friendly HTML form that matches the schema. The layout of the generated HTML form may be entirely fine-tuned through a simple declarative mechanism.

The generated HTML form includes client-side validation logic and provides direct inline feedback to the user upon form submission (provided a JSON Schema validator is available). If values are valid, the JSON Form library uses the submitted values and the data model to create the appropriate JavaScript data object.

This wiki contains the documentation of the JSON Form Library.

# Table of Contents
1. [Getting started](#getting-started)
1. [Outline of a JSON Form object](#outline)
1. [Using JSON Schema to describe your data model](#schema)
 1. [Basic JSON Schema example](#schema-basic)
 1. [Hey, that's not pure JSON Schema!](#schema-shortcut)
 1. [Supported types](#schema-supported)
 1. [Building more complex structures](#schema-complex)
 1. [Dealing with arrays](#schema-array)
 1. [Default form layout](#schema-default)
1. [Controlling the layout of the form](#fields)
 1. [Simple input fields](#fields-input)
 1. [Groups of fields](#fields-group)
 1. [Arrays](#fields-array)
 1. [Advanced fields](#fields-advanced)
1. [Form submission](#submission)
 1. [Validation](#submission-validation)
 1. [Error reporting](#submission-error)
 1. [Accessing submitted values](#submission-values)
1. [Extending JSON Form](#extending)
 1. [Field's _view_](#extending-view)
 1. [Binding to `onBeforeRender`](#extending-onbeforerender)
 1. [Binding to `onInsert`](#extending-oninsert)
1. [Examples](#examples)
1. [References](#references)
1. [Dependencies](#deps)
1. [License](#license)

# <a id="getting-started"></a>Getting started
To get started with JSON Form, you need to retrieve a copy of the repository, either cloning the git repository or downloading the repository as a [zip file](https://github.com/joshfire/jsonform/zipball/master).

Once you have a local copy on your local hard drive, open the `example.html` file which contains the following example in your favorite Web browser.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Getting started with JSON Form</title>
    <link rel="stylesheet" style="text/css" href="deps/opt/bootstrap.css" />
  </head>
  <body>
    <h1>Getting started with JSON Form</h1>
    <form></form>
    <div id="res" class="alert"></div>
    <script type="text/javascript" src="deps/jquery.min.js"></script>
    <script type="text/javascript" src="deps/underscore.js"></script>
    <script type="text/javascript" src="deps/opt/jsv.js"></script>
    <script type="text/javascript" src="lib/jsonform.js"></script>
    <script type="text/javascript">
      $('form').jsonForm({
        schema: {
          name: {
            type: 'string',
            title: 'Name',
            required: true
          },
          age: {
            type: 'number',
            title: 'Age'
          }
        },
        onSubmit: function (errors, values) {
          if (errors) {
            $('#res').html('<p>I beg your pardon?</p>');
          }
          else {
            $('#res').html('<p>Hello ' + values.name + '.' +
              (values.age ? '<br/>You are ' + values.age + '.' : '') +
              '</p>');
          }
        }
      });
    </script>
  </body>
</html>
```

This page creates a form that asks for user's name and age. The user's name is a required field, while the age is optional. The form gets rendered with two input fields and a submit button. The `onSubmit` function is called upon form submission. If you hit the `Submit` button without entering values or if the age you entered is not a number, error messages appear next to the input fields.

# <a id="outline"></a>Outline of a JSON Form object
The `$.jsonForm` function takes a JSON Form object as parameter. The basic outline of a JSON Form object is:
```javascript
{
  "schema": {
    // Object that describes the data model
  },
  "form": [
    // Array that describes the layout of the form
  ],
  "onSubmitValid": function (values) {
    // Callback function called upon form submission when values are valid
  }
}
```

The `schema` property is _required_. It describes the structured data model that must be created when the form is submitted. It is a JSON object that follows the [properties](http://tools.ietf.org/html/draft-zyp-json-schema-03#section-5.2) definition of the **JSON Schema specification**. JSON Schema lets you describe the data structure that you'd like to generate from the form as well as constraints on possible values, such as the maximum number of characters that a string may contain. Check [Using JSON Schema to describe your data model](#schema) below for more info.

The `form` property is an array that describes the list and order of fields that compose the form. This property is _optional_. In its absence, a default form is generated from the schema. The structure of a form is not necessarily flat: an item in the form array may describe a group of fields or an array. See [Controlling the layout of the form](#fields) below.

The `onSubmitValid` callback is _optional_ as well but chances are you will want to do something with the values entered by the user when the form is submitted and that callback is the easiest way around. It receives the object generated from the submitted values and the schema, provided the values are valid. If you need to do something special when submitted values are invalid for some reason, rather use the `onSubmit` callback, called whenever the form is submitted, that receives the list of errors as first parameter. Check [Accessing submitted values](#submission-values) below for an overview of the different possibilities.

# <a id="schema"></a>Using JSON Schema to describe your data model
[JSON Schema](http://tools.ietf.org/html/draft-zyp-json-schema-03) is a JSON based format for defining the structure of JSON data. The RFC specification describes the possible contents of the `schema` property in the JSON Form object. 

## <a id="schema-basic"></a>Basic JSON Schema example
Here is an example of a simple schema with two string properties: a `name` property and a `gender` property. The `gender` is a string that must match one of "male", "female" or "alien".
```json
{
  "name": {
    "title": "Name",
    "description": "Nickname allowed",
    "type": "string"
  },
  "gender": {
    "title": "Gender",
    "description": "Your gender",
    "type": "string",
    "enum": [
      "male",
      "female",
      "alien"
    ]
  }
}
```

The JSON Form library uses the data schema to validate submitted values. For instance, the following JSON object is valid against the above schema:
```json
{
  "name": "François Daoust",
  "gender": "male"
}
```
... whereas the following object is not both because the name is not a string and because the gender is not one of the allowed values:
```json
{
  "name": 42,
  "gender": "machine"
}
```

More importantly, the JSON Form library uses the data schema to build the corresponding form. For instance, JSON Form would create the following form for this basic example (note the use of a select field for the gender enumeration):

**TODO: upload image**

## <a id="schema-shortcut"></a>Hey, that's not pure JSON Schema!
If you've already played with JSON Schema, something may bug you in the above example: it is not fully compliant with JSON Schema. The example should rather be:
```json
{
  "type": "object",
  "properties": {
    "name": {
      "title": "Name",
      "description": "Nickname allowed",
      "type": "string"
    },
    "gender": {
      "title": "Gender",
      "description": "Your gender",
      "type": "string",
      "enum": [
        "male",
        "female",
        "alien"
      ]
    }
  }
}
```

In other words, the wrapping `object` is missing:
```json
{
  "type": "object",
  "properties": {
    contents
  }
}
```

True. Good catch, thanks for noticing... It just happens that, in basically all cases in JSON Form, the first level is going to be an object, so you may simply omit that level and start with the `contents` part directly. That said, if you prefer to stick to a pure JSON Schema format, you can! In fact, if your `contents` part defines a property named `properties`, you _must_ define the wrapping context, otherwise JSON Form won't know that you're talking about a `properties` property and will rather think that you're talking about an object whose properties are the children of the `properties` property. See the problem? Don't worry if you don't, simply avoid fields named `properties` and you'll be safe no matter what.

## <a id="schema-supported"></a>Supported types
JSON Form supports all JSON Schema [types](http://tools.ietf.org/html/draft-zyp-json-schema-03#section-5.1) that make sense in the context of an HTML form:
* `string` for strings
* `number` for numbers, including floating numbers
* `integer` for integers
* `boolean` for booleans
* `array` for arrays
* `object` for objects.

In particular, `null` is not supported because it does not mean much in an HTML form. `any` is not supported either because it's hard to come up with a practical input field that can create any type of data.

Types are the most straightforward constraint you can put on property values. You may add more constraints through other JSON Schema properties. We've already seen `required` to enforce the presence of a value and `enum` as a way to define a list of possible values. You may also use `maxLength` or `pattern` for instance to add constraints that match your needs.

## <a id="schema-complex"></a>Building more complex structures
The `object` type is interesting as it allows to go to a deeper level and build more complex structures. For instance, you may want to separate properties about an author from the rest of the properties to produce the following data structure:
```json
{
  "message": some text,
  "author": {
    "name": name,
    "gender": gender,
    "magic": magic_number
  }
}
```

The following JSON Schema would do the trick (omitting the wrapping `object` as usual):
```json
{
  "message": {
    "type": "string",
    "title": "Message"
  },
  "author": {
    "type": "object",
    "title": "Author",
    "properties": {
      "name": {
        "type": "string",
        "title": "Name"
      },
      "gender": {
        "type": "string",
        "title": "Gender",
        "enum": [ "male", "female", "alien" ]
      },
      "magic": {
        "type": "integer",
        "title": "Magic number",
        "default": 42
      }
    }
  }
}
```

From the schema, JSON Form would generate the following form

*TODO: upload image*

## <a id="schema-array"></a>Dealing with arrays


## <a id="schema-default"></a>Default form layout


# <a id="fields"></a>Controlling the layout of the form
## <a id="fields-input"></a>Simple input fields
## <a id="fields-group"></a>Groups of fields
## <a id="fields-array"></a>Arrays
## <a id="fields-advanced"></a>Advanced fields
# <a id="submission"></a>Form submission
## <a id="submission-validation"></a>Validation
## <a id="submission-error"></a>Error reporting
## <a id="submission-values"></a>Accessing submitted values
# <a id="extending"></a>Extending JSON Form
## <a id="extending-view"></a>Field's view
## <a id="extending-onbeforerender"></a>Binding to onBeforeRender
## <a id="extending-oninsert"></a>Binding to onInsert
# <a id="examples"></a>Examples
# <a id="references"></a>References

# <a id="deps"></a>Dependencies
At a minimum, the JSON Form library depends on:
- [jQuery](http://jquery.com/)
- The [Underscore.js](http://documentcloud.github.com/underscore/) utility belt

The JSON Form library may require further libraries, depending on the features you need for the forms you need to render. In particular:
- [Bootstrap](http://twitter.github.com/bootstrap/) v2.0.3 or above is more or less needed (unless you enjoy ugly forms, that is) if you don't provide your own styles. JSON Form only needs the ```bootstrap.css``` file.
- The [JSON Schema Validator](https://github.com/garycourt/JSV) is used to detect and report validation errors upon form submission. The [deps/opt](https://github.com/joshfire/jsonform/tree/master/deps/opt) folder contains a "build" of the JSON Schema Validator for use in JSON Form.
- [Bootstrap Dropdowns](http://twitter.github.com/bootstrap/javascript.html#dropdowns) v2.0.3 or above is needed for ```imageselect``` fields.
- [jQuery UI Sortable](http://jqueryui.com/demos/sortable/) v1.8.20 or above is required for drag-and-drop support within arrays and tabarrays. Note the plugin itself depends on jQuery IU Core, jQuery UI Mouse, and jQuery UI Widget.
- [wysihtml5](http://jhollingworth.github.com/bootstrap-wysihtml5/) is required if the form uses ```wysihtml5``` textarea fields.

All of these libraries are in the [deps](https://github.com/joshfire/jsonform/tree/master/deps) folder, although you might want to check their respective Web site for more recent versions.

> NB: JSON Form also uses ```JSON.parse``` and ```JSON.stringify``` which is normally already natively supported by all modern browsers. You may use a JSON library otherwise.

# <a id="license"></a>License
The JSON Form library is available under the [MIT license](https://raw.github.com/joshfire/jsonform/master/LICENSE).

All the libraries that JSON Form may depend on are licensed under the MIT license, except for the JSON Schema Validator, licensed under the BSD 3 Clause license.