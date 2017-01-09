To be able to use the reverse functionality on the client side, some javascript code is generated and imported in your pages. Once you've done this, you will be able to get the urls you defined in any of your urls.py file through their name.

The generated js code consists in a gloabl object, by default named `Url`, which provides the `reverse()` method.

## `reverse()` signature
    function reverse(view_name, args, kwargs)
where the second and third argument are named after classical python arguments.
* `view_name` (**mandatory**) is the (namespaced) name of the view. Must be a string
* `args` (**optional**, see note) if specified, must be an array of values to be associated to the positional arguments of the url pattern, if any
* `kwargs` (**optional**, see note) if specified, must be an object where the labels correspond to named argument in the pattern, and the values are the values that will be assigned to that pattern parameter

### Note
If the url contains a `N` positional parameters the initializing array __must__ contain at least `N` elements. Similarly, if the url contains `M` named parameters, the corresponding initializing object __must__ contain the bindings for __all__ `M` parameters. It doesn't matter if there are more, but if they're not enough the url cannot be properly initialized and a javascript error is thrown.

## Example
Let's say you have this situation:
```python
# root urls.py
urlpatterns = [
    ...
    url(r'^$', views.index, name='index'),
    url(r'^someapp/', include('someapp.urls')),
    url(r'^ns_app/', include('ns_app.urls', namespace='nsapp')),
    ...
]
```
```python
# someapp urls.py
urlpatterns = [
    ...
    url(r'^details/(\d+)/(?<section>.+)/$', views.details, name='details'),
    ...
]
```
```python
# ns_app urls.py
urlpatterns = [
    ...
    url(r'^list/(?<group>\d+)/$', name='list_group'),
    url(r'^blog/(?<year>[0-9]{4})/(?<month>)0?[1-9]|1[0-2]/(\d+)$', views.article, name='article'),
]
```
You can get the url associated with those named views in your javascript like this:
```javascript
var index_url = Url.reverse('index'); // '/'
var details_url = Url.reverse('details', [12], {section: 'A3'}); // '/someapp/details/12/A3/'
var list_group_url = Url.reverse('nsapp:list_group', {group: '09'}); // '/ns_app/list/09/'
var article_url = Url.reverse('nsapp:article', [10], {year:2016, month: 5}); // '/ns_app/blog/2016/5/10/'
```
As you can see, you can have both positional and named parameters in a url (or not at all, but that's not very useful as you could then insert the url from your template directly), and use namespaces as well.

The following rules apply for the `Url.reverse()` function:
* The first argument is the name of the view we want to get the url of, with its namespace if any
* Positional parameters can be initialized, if any, passing an array with the values in the order they appear in the url
* Named parameters can be initialized, if any, passing an object that maps each name to its value
* If the url contains both positional and named parameters, the second argument has to be the array of the value for the positional ones and the third argument the object for the named ones

Note that the _article_ pattern allow the month not to have the leading 0; if that wasn't the case we had to set the javascript variable for the month to the string `'05'` instead of the integer `05`. That's because when the integer is converted to string it doesn't retain any leading zero.

### `Url` javascript object
If you ever need them, the `Url` object provides these members:
* `reverse`: the function described above
* `patterns`: the object containing the raw patters included in this script. The key is the namespaced view name and the value is the corresponding python regex pattern
* `DEBUG`: set this to `true` to turn on the logging of the reversing process in the browser console