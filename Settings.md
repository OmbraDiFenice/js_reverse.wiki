If you have some name clashes problems you can change the default settigns by specifying these values in your main `settings.py` file:
```python
JS_REVERSE = {
    'ALL_NAMES': '*',
    'JS_OBJECT_NAME': 'Url',
}
```
Since the aim is to reduce the name clashes, the options are provided as a dictionary of the single `JS_REVERSE` variable. The very root variable name here, `JS_REVERSE`, is just the uppercased value of the `name` property in the `js_reverse.apps.JsReverseConfig` _AppConfig_ class. This makes it less likely that you have any other variable with the same name in the global scope of your project `settings.py`.

The values shown above are the default one:
* `ALL_NAMES` is the wildcard which allows to select and include all the named views inside a particular namespace. It is very unlikely that you will have a view named as the default value, but still I thought that it could worth give the chance to change it
* `JS_OBJECT_NAME` is the name of the generated javascript object. Since this will be a global name in your html page you could find yourself in the situation where you already have a global variable named as the default. In that case you can change this to something else