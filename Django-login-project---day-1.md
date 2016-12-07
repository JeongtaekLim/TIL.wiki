# Django login project - day 1
Try to make welcome page with login session & bootstrap.
What I want to do is Just write some tips and informations for next time.
I don't want to use my time for research about my project whether it is large or small.
This is a start point for me to prevent to use my time meaningless.

## Init of project
When you want to make a new django module, you have to make below things under directory of new module.
* ``__init__.py``
* ``setting.py``
* ``urls.py``
* ``wsgi.py``

These files are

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
### Conclusion
If I want to make login feature, I have to modify two parts.
- <form> tag's action
- text field's {{ form.username }}, {{ form.password }}
```
<form method="post" action="{% url 'django.contrib.auth.views.login' %}">
{% csrf_token %}
                        <p class="bs-component">
                            <table>
                                <tr>
                                    <td>{{ form.username.label_tag }}</td>
                                    <td>{{ form.username }}</td>
                                </tr>
                                <tr>
                                    <td>{{ form.password.label_tag }}</td>
                                    <td>{{ form.password }}</td>
                                </tr>
                            </table>
                        </p>
                        <p class="bs-component">
                            <center>
                                <input class="btn btn-success btn-sm" type="submit" value="login" />
                            </center>
                        </p>
                        <input type="hidden" name="next" value="{{ next }}" />
                    </form>
```