### Contents
- [Init Project](https://github.com/JeongTaekLim/TIL/wiki/Init,-Migration,-Queryset#init-of-project)
- [Model Migration](https://github.com/JeongTaekLim/TIL/wiki/Init,-Migration,-Queryset#model-migration)
- [Play with Queryset](https://github.com/JeongTaekLim/TIL/wiki/Init,-Migration,-Queryset#play-with-queryset)

New start with book 'Django By Example'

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