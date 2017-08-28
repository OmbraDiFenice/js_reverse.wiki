On the server side you have 2 ways to use this app:

1. Through the provided custom template tag
2. Generating a static javascript file and include that file in your pages

## Method 1: template tag
This app defines the `{% js_revese %}` custom template tag. When included, it outputs the required javascript code to use.
As stated [above](https://github.com/OmbraDiFenice/js_reverse/wiki/Server-side#method-1-template-tag), this method is a bit computationally expensive for large projects, as the entire url tree is walked recursively _every time_ the template is rendered. This method is useful in development, when you might not know completely which views you're going to need in your html. For a faster solution use the [method 2](https://github.com/OmbraDiFenice/js_reverse/wiki/Server-side#method-2-generated-static-file) below.

The usage is very simple; in your template first load the tag and then use it:
```html
{% load js_reverse %}
...
<head>
...
{% js_reverse %}
...
</head>
<body>
    <script> /* some client-side code that calls Url.reverse() as described in the client side usage section */ </script>
</body>
...
```
This will generate the an `Url` object in your page capable of reverse any named view in your project.

Now a nice feature: let's say you don't need _all_ the views to be reversed in your template, but just some of them; you can pass as many arguments as you want to the tag, specifying which views you want to include. Using the previous example, you can have:
```html
<head>
...
{% js_reverse 'index' 'details' %}
...
</head>
```
The generated `Urls` will include only the the `index` and `details` named views. This means that you can reverse those two names, but not the `nsapp:list_group` or `nsapp:article` names:
```javascript
console.log(Url.reverse('index')); // '/'
console.log(Url.reverse('details', [12], {section: 'A3'})); // '/someapp/details/12/A3/'
console.log(Url.reverse('nsapp:list_group', {group: '09'})); // Uncaught URL name "nsapp:list_group" not found
console.log(Url.reverse('nsapp:article', [10], {year:2016, month: 5})); // Uncaught URL name "nsapp:article" not found
```

Even better, you can use the `*` wildcard to specify __all__ the views inside a namespace. This has 2 benefits:

1. it can significantly reduce the number of names to provide as argument to the template tag, useful if you're building a template for a specific app which, in theory, makes use of just one - or very few - namespaces
2. it can speed up a bit the server-side recursive visit of the urls tree, as any branch of unspecified namespace is trimmed off

```html
<head>
...
{% js_reverse 'nsapp:*' 'index' %}
...
</head>
```
```javascript
console.log(Url.reverse('index')); // '/'
console.log(Url.reverse('details', [12], {section: 'A3'})); // Uncaught URL name "details" not found
console.log(Url.reverse('nsapp:list_group', {group: '09'})); // '/ns_app/list/09/'
console.log(Url.reverse('nsapp:article', [10], {year:2016, month: 5})); // '/ns_app/blog/2016/5/10/'
```
Of course you can mix the wildcard and regular view names. If a name is specified more than once (either explicitly or implicitly using the wildcard), the corresponding pattern will be included only once.

The basic `{% js_reverse %}` form of the template tag is equivalent to `{% js_reverse '*' %}`.
You can't include all views that don't have a namespace using the wildcard, i.e. you __cannot__ do this: `{% js_reverse '.:*' %}` or `{% js_reverse 'None:*' %}` or anything on the lines. To include those views use their name explicitly.

## Method 2: generated static file
This method is the same I found in various other app like this. You use the included django-admin command `js_reverse_dump` to create a plain old javascript file which can then be included in your html as usual.
As stated [above](https://github.com/OmbraDiFenice/js_reverse/wiki/Server-side#method-1-template-tag), this method will yeld faster server-side execution because the (recursive) python function that builds the url name-pattern dictionary will run only once (when you issue the command) as opposed to the method 1, where the same function is fired _every time_ a template that include the `{% js_reverse %}` tag is rendered. Therefore, this method is preferred in production, when all the links are final, while the former is very useful in development, where you are still building the functionality, might don't know exactly which links you're going to need and don't want to bother about incomplete javascript reversing.

To generate the file issue this command, from your project root:
```sh
~/myproject $ python manage.py js_reverse_dump
```
This will create (or overwrite) a file named `js_reverse.js` in your current directory.
The command accepts some optional arguments. Leaving out the default ones (provided by Django for free) you have:
```
usage: manage.py js_reverse_dump [--filename [<filename>]]
                                 [--static [<create static>]]
                                 [--viewname <view name> [<view name> ...]]

Create a javascript file that defines the Url object and its initialization with
the specified view names

  --filename [<filename>]
                        The output file name to use (default: "js_reverse.js")
  --static [<create static>]
                        Wether to create a copy of this file in this default
                        app static directory (default: "no"). Accepted values
                        are: true, 1, y, yes, only, false, 0, n, no. If 'only'
                        is given, only the file in the static directory will
                        be produced
  --viewname <view name> [<view name> ...]
                        Space separated list of view names (with namespaces)
                        to include in the generated script. (default: "*")
```
Note that if  you specify some values in your project `settings.py` file that affect the defaults (see [Settings](https://github.com/OmbraDiFenice/js_reverse/wiki/Settings)), those values will be displayed in the help as well.

Some more words about these options, in order of relevance:
* The `--viewname` option allow you to give one or more view names which will be available in the generated script. It works exactly as the arguments given to the template tag, meaning it will accept namespaced names and the wildcard.
* If you specify the `--static yes` option, a copy of the generated file will be put in the default static folder of the `js_reverse` app besides the one in your current directory. The folder for static files is `js_reverse/static/js_reverse/`. 
If you give `--static only` instead, you will find the generated file _only in the static directory of the js_reverse app_ and __not__ in your current directory. 
The static file will work out of the box with the default Django 1.10 `settings.py` file, just use it in your templates like this:
```html
{% load static %}
...
<head>
...
<script src="{% static 'js_reverse/js_reverse.js' %}"></script>
...
</head>
...
```
* Finally, the `--filename` option allows you to define a different name for the generated javascript file.