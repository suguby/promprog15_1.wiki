# Django

***


## Создание проекта. (Ubuntu 14.04)

### Шаг 1: Создание и активация виртуального окружения.
```bash
virtualenv -p /usr/bin/python3.4 ~/venv/my_django
```
 
_в данном случае используем системный python 3.4_
```bash
source ~/venv/my_django/bin/activate
```
активируем новое виртуальное окружение, в случае успеха видим (my_django)user@pc: ~ $ 

### Шаг 2: Установка django.

```bash
pip install django
```

при необходимости установить определенную версию: pip install Django==1.6.2

### Шаг 3: Создание нового проекта.
```bash
django-admin startproject my_django
```
в текущем каталоге появиться новый каталог "my_django", переходим в него командой `cd my_django/`.
Проверим проект выполнив команду `./manage.py runserver` или `python manage.py runserver`.
В случае появиться подобное сообщение, говорящее, что сервер запущен (на ошибки не обращаем внимание).

```bash
Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

November 17, 2015 - 20:41:12
Django version 1.8.6, using settings 'my_django.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```
Открыв в браузере `http://127.0.0.1:8000/` - должно появиться сообщение: `It worked!
Congratulations on your first Django-powered page.`