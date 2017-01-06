## For the impatients
Just some bits of raw code to get you the idea of the usage. The same code will be used in the next examples. Read on for the details.
```python
# root urls.py
urlpatterns = [
    url(r'^$', views.index, name='index'),
    url(r'^someapp/', include('someapp.urls')),
    url(r'^ns_app/', include('ns_app.urls', namespace='nsapp')),
]
```
```python
# someapp urls.py
urlpatterns = [
    url(r'^details/(\d+)/(?<section>.+)/$', views.details, name='details'),
]
```
```python
# ns_app urls.py
urlpatterns = [
    url(r'^list/(?<group>\d+)/$', name='list_group'),
    url(r'^blog/(?<year>[0-9]{4})/(?<month>)0?[1-9]|1[0-2]/(\d+)$', views.article, name='article'),
]
```
```html
<!-- template.html -->
{% load js_reverse %}
<head>
...
{% js_reverse 'nsapp:*' 'index' %}
</head>
<body>
...
<script>
    console.log(Url.reverse('index')); // '/'
    console.log(Url.reverse('details', [12], {section: 'A3'})); // Uncaught URL name "details" not found
    console.log(Url.reverse('nsapp:list_group', {group: '09'})); // '/ns_app/list/09/'
    console.log(Url.reverse('nsapp:article', [10], {year:2016, month: 5})); // '/ns_app/blog/2016/5/10/'
</script>
```