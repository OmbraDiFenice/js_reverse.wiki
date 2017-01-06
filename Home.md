#Foreword
Like many others, after started learning and using Django I found myself in need of a way to reuse the reverse url service for parametrized url patterns on the client side. This happened to me when I was trying to build a project using the REST approach; I needed a way to build addresses to use in my ajax calls, and I wanted to stick with the DRY that Django offers through view names and namespaces.

After googling a bit I decided to write my own Django app to provide a simple way to address this problem. Actually, there are already many apps like this around (and I didn't even look that much). So, why did I write another one?

First reason is that I felt that this could be a nice way to keep learning Django, and I did learn nice features like custom tags and diango-admin commands. I also learned a bit more the python language itself (I'm a beginner with this one too, I usually write in Java)

Second reason is that all the apps I found worked like this:

1. create a plain *.js file through a custom django-admin command
2. import the generated file in your html/templates

What I don't like with this approach is that you need to add an extra developement step (point 1) every time you add some new views to _any_ urls.py file. If, like me, you're not using something to automate these actions, like a makefile or Grunt, you will have to remember to issue the command manually _every time_. This is very annoying. Yes, I know, I should start using those tools... and I will. Sooner or later.

My approach was to create a small custom tag that generates the required javascript code and plugs it in the page where it is included. That's all the work needed to make the whole thing work.
Of course, this means that the python code that produces the javascript will run _each time_ the template is rendered. This could be computationally expensive, as this code makes use of recursive functions that explore the url inclusion tree. That's why I also included the generation of a static js file using the procedure described above as an alternative option.
Still, using the custom tag you can speed up the developement process and even using it in production could be feasable if you don't have a huge amount of nested named views.

So yeah, I built something probably useless, probably buggy and that someone has probably already wrote years ago, but it was fun and I learned something :)