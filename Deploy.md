# Инструкция по деплою (uWSGI + Nginx)
тестировалось на VPS хостинге x5x.ru (не реклама) и репозиторием на bitbucket


### Шаг 1: Выбор ОС.
1.1 Ubuntu Server 14.04

### Шаг 2: Подготовительные работы.
2.1 Обновляемся и удалем апач, которым нас одаривает хостинг (касается x5x), ну и немного необходимого
```bash
apt-get update
apt-get upgrade
apt-get remove apache2
apt-get install nano mc git
```
2.2 Создаем нового пользователя и дадим ему права
```bash
adduser <user>
usermod -G sudo,www-data,adm <user>
```
2.3 Разберемся с ключами.
```bash
ssh-keygen
```

Далее копируем ключ из `~/.ssh/id_rsa.pub` в настройки репозитория и копируем свой в `~/.ssh/authorized_keys`, заходим под пользовтелем и дальше выполняем все в нем (в нем тоже можно повторить операцию с ключами, тут уже как нравиться и как будете действовать в дальнейшем). 

2.4 Установка пакетов.
```bash
sudo apt-get install build-essential python-dev libpcre3  libpcre3-dev
sudo apt-get install python3-pip libpq-dev python-dev postgresql postgresql-contrib python-pip
```

### Шаг 3: Настройка проекта.
3.1 Скачиваем проект из репозитория
```bash
git clone git@bitbucket.org:<bitbucket_user>/<project>.git
```
3.2 Настройка виртуального окружения (файлы положим в каталог venv -> название проекта)
```bash
sudo pip install --upgrade virtualenv
virtualenv -p /usr/bin/python3.4 ~/<proj>/venv/<proj>
source ~/<proj>/venv/<proj>/bin/activate
pip install -r requirements.txt
```
в случае успеха увидим название окружения в строке.

3.3 Настройка БД
```bash
pip install psycopg2 
sudo su - postgres
createdb your_db
createuser -P your_db_user
psql
postgres=# GRANT ALL PRIVILEGES ON DATABASE yout_blog_db TO your_db_user;
```
идем в settings.py и прописываем нашу бд
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'your_db',
        'USER': 'your_db_user',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '',
    }
}
```
переходим в каталог с проектом и делаем `./manage.py migrate`, если все хорошо, то миграции спокойно пройдут.  

3.4 Промежуточная проверка.
```bash
./manage.py runserver 0.0.0.0:8000
```
если все хорошо то по адресу `http://000.000.000.000:8000/` - можно будет увидеть проект. 

### Шаг 4: Настройка Nginx и uWSGI.
4.1 Nginx.
```bash
sudo apt-get install nginx
mkdir conf
mkdir extra
cd conf
nano nginx.conf
```
в `nginx.conf` прописываем наш конфиг
```
upstream django {
    server unix:///home/<user>/<proj>/extra/<proj>.sock;
}
server {
    # the port your site will be served on
    listen      80;
    # the domain name it will serve for
    server_name 000.000.000.000;
    charset     utf-8;
    # max upload size
    client_max_body_size 75M;
    # Django media
    location /media  {
        alias /home/<user>/<proj>/extra/media;
    }
    location /static {
        alias /home/<user>/<proj>/extra/static;
    }
    location / {
        uwsgi_pass  django;
        include     /home/<user>/<proj>/conf/uwsgi_params;
    }
}
```
далее создаем ярлык, папкиб файлы и перезапускаем сервер
```bash
mkdir /path/to/project/extra/media
mkdir /path/to/project/extra/static
touch /path/to/project/conf/uwsgi_params
touch /path/to/project/extra/<proj>.sock
sudo ln -s /path/to/project/nginx.conf /etc/nginx/sites-enabled/
sudo service nginx restart
```
если все хорошо, должны увидеть [OK]

4.2 uWSGI.

```bash
pip3 install uwsgi (под root)
touch /path/to/project/conf/uwsgi.ini
touch /path/to/project/extra/uwsgi.log
touch /path/to/project/extra/uwsgi.reload
cd /path/to/project/conf/
wget https://raw.githubusercontent.com/nginx/nginx/master/conf/uwsgi_params 
```
в uwsgi.ini пишем конфиг
```
[uwsgi]
chdir           = /path/to/project/
module          = <proj>.wsgi:application
home            = /path/to/project/venv/<proj>
master          = True
processes       = 4
socket          = /path/to/project/extra/<proj>.sock
vacuum          = True
uid             = <proj>
gid             = <proj>
daemonize       = /path/to/project/extra/uwsgi.log
touch-reload    = /path/to/project/extra/uwsgi.reload
```
```bash
touch /path/to/project/extra/django.log
```
в сетингах ставим `DEBUG = True`
дописываем 
```
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': os.path.join('extra','django.log'),
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'DEBUG',
            'propagate': True,
        },
    },
}
```

в `/etc/rc.local` пишем `/usr/local/bin/uwsgi --ini /path/to/project/uwsgi.ini` что бы при рестарте uwsgi стартовал самостоятельно.

4.3 STATIC.
```bash
mkdir /path/to/project/extra/static
```

в сетингах пишем `STATIC_ROOT = os.path.join('extra','static')` и выполняем `./manage.py collectstatic`