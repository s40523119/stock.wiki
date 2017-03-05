新建專案 
django-admin.py startproject project-name

新建APP
python manage.py startapp app-name

同步數據庫
python manage.py makemigrations

啟動伺服器
python manage.py runserver

django 命令列
python manage.py shell

將app加到settings.py中的INSTALL_APPS中
修改 mysite/mysite/settings.py


INSTALLED_APPS = (

    'django.contrib.admin',

    'django.contrib.auth',

    'django.contrib.contenttypes',

    'django.contrib.sessions',

    'django.contrib.messages',

    'django.contrib.staticfiles',
 
    'app-name',

)

