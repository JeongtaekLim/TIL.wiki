### Contents
- [Init Project](https://github.com/JeongTaekLim/TIL/wiki/Init,-Migration,-Queryset#init-of-project)
- [Model Migration](https://github.com/JeongTaekLim/TIL/wiki/Init,-Migration,-Queryset#model-migration)
- [Play with Queryset](https://github.com/JeongTaekLim/TIL/wiki/Init,-Migration,-Queryset#play-with-queryset)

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
If you want to start mysite, 
```
$ django-admin startproject mysite
```
When you have to add new app,
```
$ python manage.py startapp blog
```
```
DATABASES = {
'default': {
    'ENGINE': 'django.db.backends.mysql',
    'NAME': 'testdb',   # Name of database instance
    'HOST': '127.0.0.1',
    'PORT': '3306',
    'USER': 'root',
    'PASSWORD': 'password',
}}
```
### Model Migration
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