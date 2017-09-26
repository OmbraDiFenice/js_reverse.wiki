There is also a test included in the application. You can test both the server side and the client side (the generated javascript).

## Server side
This is the easiest to test, just install the app in your project and then run

```sh
~/myproject $ python manage.py test js_reverse
```

## Client side
This requires slightly more work. You will need to install the app and temporairly replace the `urlpatterns` definition in your root `urls.py` to point to the one defined in the `test` app inside the js_reverse folder. You can do this by adding the following lines to the bottom of your root `urls.py` file

```python
# root urls.py
import js_reverse.views
urlpatterns = [ url(r'^', include('js_reverse.tests.urls')), ]
```

Then you can check the test results by opening the root url of your server (e.g. if you're firing the test server using `./manage runserver` you will need to visit `http://localhost` in your browser). Note that this will temporairly make any other application pointed by your root `urls.py` file unaviable. When you're done testing just remove the lines above to restore your previous configuration.

### Note about the client side test
The client side test makes use of the [QUnit](http://qunitjs.com/) library made available from the site itself. Therefore you will need a working internet connection for this to work.

This choice was made to avoid assuming that your project includes the `staticfiles` app or any other local structure to refer to local javascript files.
This also means that the only client side test is about the `js_reverse` tag, not the generated static javascript file, but since both of them are produced with the exact same code this shouldn't be a problem. Anyway, if you want to test the other method as well it's not that difficult, just generate the file with the provided [management command](https://github.com/OmbraDiFenice/js_reverse/wiki/Server-side#method-2-generated-static-file) and edit the `test` template to use that file instead of the tag.