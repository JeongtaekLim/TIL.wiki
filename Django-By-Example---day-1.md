# Django login project - day 2
New start with book 'Django By Example'

### Init of project
When you want to install django with python3 you should set virtualenv as python3 first
```
$ virtualenv -p python3 venv
```
Then, install django
```
$ pip install django
```
Also you may need mysqlclient for using MySQL
```
$ pip install mysqlclient
```

```
DATABASES = {
'default': {
    'ENGINE': 'django.db.backends.mysql',
    'NAME': 'testdb',   // Name of database instance
    'HOST': '127.0.0.1',
    'PORT': '3306',
    'USER': 'root',
    'PASSWORD': 'password',
}}
```
### Model migration
* Make migration
As a result of below command, you can see raw SQL in ``blog/migrations/``
    ```
    $ python manage.py makemigrations blog
    ```
* Do migration
    ```
    $ python manage.py migrate
    ```

### Play with QuerySet
* Start shell
    ```
    $ python manage.py shell
    ```
* Import
    ```
    >>> from django.contrib.auth.models import User
    >>> from blog.models import Post
    ```
* Create
    ```
    >>> post = Post(title='One more post',
    slug='one-more-post',
    body='Post body.',
    author=user)
    ```
* Save
    ```
    post.save()
    ```
* Filter
Both are same cases
    ```
    >>> Post.objects.filter(publish__year=2015, author__username='admin')
    ```
    ```
    >>> Post.objects.filter(publish__year=2015)\
                        filter(author__username='admin')
    ```
* Create model manager
    ``models.py``
    ```
        class PublishedManager(models.Manager):
            def get_queryset(self):
                return super(PublishedManager, self).get_queryset()\
                            .filter(status='published')
    ```

### Sending e-mails width Django ``page.39``
I skip this chapter because I have no information about it.
I should take a look this chapter later soon


* The outer mysite/ root directory is just a container for your project. Its name doesn’t matter to Django; you can rename it to anything you like.
* ``manage.py``: A command-line utility that lets you interact with this Django project in various ways. You can read all the details about ``manage.py`` in django-admin and ``manage.py``.
* The inner mysite/ directory is the actual Python package for your project. Its name is the Python package name you’ll need to use to import anything inside it (e.g. mysite.urls).
* ``mysite/__init__.py``: An empty file that tells Python that this directory should be considered a Python package. If you’re a Python beginner, read more about packages in the official Python docs.
* ``mysite/settings.py``: Settings/configuration for this Django project. Django settings will tell you all about how settings work.
* ``mysite/urls.py``: The URL declarations for this Django project; a “table of contents” of your Django-powered site. You can read more about URLs in URL dispatcher.
* ``mysite/wsgi.py``: An entry-point for WSGI-compatible web servers to serve your project. See How to deploy with WSGI for more details.

### Tip
* When you want to copy multiple files in linux
    ```
    cp {file1 file2} /home/usr/destination/
    ```
* If you want to let know database changes to django
    ```
    $ python manage.py makemigrations {modelname}
    $ python manage.py migrate
    ```

### Add new module
  - ``apps.py``
    ```
    from django.apps import AppConfig
    
    class LoginConfig(AppConfig):
        name = 'login'
    ```
  - ``models.py``
    ```
    from django.db import models
    
    # Create your models here.
    ```
  - ``urls.py``
    ```
    from django.conf.urls import include, url
    from django.contrib import admin
    
    from . import views
    
    urlpatterns = [
        url(r'^$', views.index, name = 'index'),
    ]
    ```
  - ``views.py``
    ```
    from django.http import HttpResponse
    from django.template import loader
    
    def index(request):
    	template = loader.get_template('login/index.html')
    	return HttpResponse(template.render(request))
    ```
Ah, don't forget to add new model's information at main app's configuration file
- ``mysite/settings.py``
    ```
    INSTALLED_APPS = [
        'login.apps.LoginConfig',
        ...
    ```
- ``mysite/urls.py``
    ```
    urlpatterns = [
    	url(r'^login/', include('login.urls')),
        ...
    ```
