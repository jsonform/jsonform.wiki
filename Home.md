**This documentation is work in progress and very incomplete for the time being. Please check the [JSON Form Reference](http://developer.joshfire.com/doc/dev/ref/jsonform) in the meantime.**

# Overview
The JSON Form library is a JavaScript client-side library that takes a structured data model defined using [JSON Schema](http://json-schema.org/) as input and returns a [Bootstrap](http://twitter.github.com/bootstrap/)-friendly HTML form that matches the schema. The layout of the generated HTML form may be entirely fine-tuned through a simple declarative mechanism.

The generated HTML form includes client-side validation logic and provides direct inline feedback to the user upon form submission (provided a JSON Schema validator is available). If values are valid, the JSON Form library uses the submitted values and the data model to create the appropriate JavaScript data object.

This wiki contains the documentation of the JSON Form Library.

# Table of Contents
1. [Getting started](#getting-started)
1. [Outline of a JSON Form object](#outline)
1. [Using JSON Schema to describe your data model](#schema)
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
The example below creates a form that asks for the user's name and age. The user's name is a required field, while the age is optional.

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

Loading this page in a browser renders a form with two input fields and a submit button. The ```onSubmit``` function is called upon form submission. If you press "Submit" without entering values or if the age you enter is not a number, error messages appear next to the input fields.

> NB: Paths in this example are relative to the root of the JSON Form project.

# <a id="outline"></a>Outline of a JSON Form object
The `$.jsonForm` function takes a JSON Form object as parameter. The basic outline of a JSON Form object is:
```javascript
{
  "schema": {
    // Data schema object
  },
  "form": [
    // Form layout array
  ],
  "onSubmit": function (error, values) {
    // Callback function called upon form submission
  }
}
```

The `schema` property is required. It describes the structured data model that must be created when the form is submitted. It is a JSON object that follows the [properties](http://tools.ietf.org/html/draft-zyp-json-schema-03#section-5.2) definition of the JSON Schema specification. Using JSON Schema allows to define the expected data structure and constraints on values, such as the maximum number of characters that a string value may contain. Check [Using JSON Schema to describe your data model](#schema) for more info.

The `form` property is optional. In its absence, a default form is generated from the schema. Each item in the array describes a section of the resulting form. The order of the sections in the generated HTML form follows the order of the items in the array. See [Controlling the layout of the form](#fields) for details.

The `onSubmit` callback is optional as well, but you'll probably want to do something with the values entered by the user upon form submission one way or the other. Check [Accessing submitted values](#submission-values) for an overview of the different possibilities.


## Submission callback


# <a id="schema"></a>Using JSON Schema to describe your data model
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