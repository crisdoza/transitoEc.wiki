# Comandos
### Actualizamos el sistema 
```python
sudo apt-get
``` 
### Instalamos 
```python
sudo apt-get install postgresql
``` 
### Instalo el servidor de postgres
```python
sudo apt-get install postgresql-server-dev-9.3
``` 
### Entrar a psql
```python
sudo -u postgres psql
``` 
##Creacion de db
### creacion de una base en postgres
```python
create database prueba-base witg owner=postgres;
```
###Entrar a la base
```python
psql - h localhost -U postgres prueba-base
``` 
## Instalacion de django
###Intalacion de dev
```python
sudo apt-get install python-dev
```
###Instalacion de setuptools
```python
sudo apt-get install python-setuptools
```
###Instalacion del servidor
```python
sudo apt-get install postgresql-server-dev-9.3
```
### instalo el pip
```python
sudo easy_intall pip
``` 
###Con el pip instalamos las librerias de python
```python
pip install psycopg2
``` 
```python
pip install django==1.8
``` 


###Sql BASE DE DATOS
[proyecto respaldo](https://www.dropbox.com/s/m14hbq5iavl40na/base-respaldo.sql?dl=0)
###Crear tablas e importar datos
```python
psql -U postgres -W -h localhost base_transito < base-respaldo.sql
``` 
###Entras a la base de datos
```python
psql -h localhost -U postgres base_transito
``` 
### Muestra las tablas de la db
```python
\d
``` 
##Virtualenv
### crear un entorno
```python
virtualenv direccion nomb entorno
``` 
### Activar entorno
```python
source bin/activate
``` 
### Desactivar entorno
```python
deactivate
``` 
##Entramos al entorno
###Importar .sql a una base de datos
```python
psql -U postgres -W -h localhost base_transito < /home/salae/Escritorio/misentornos/DB/base-respaldo.sql
``` 
```python
psql
```
#cambiamos clave de un usuario
```python
\password postgres 
``` 
#ver datos
```python
select * from vehiculos;
``` 
###Dentro del entorno
#Iniciamos nuestro proyecto
```python
django-admin startproject transito_ec
``` 
###Configurar el settings
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'base_transito',
        'USER':'postgres',
        'PASSWORD':'doza',
        'HOST':'127.0.0.1',
        'PORT':'5432',
    }
}
```
###Integracion de la base de datos a mi modelo
```python
python manage.py inspectdb > mimodelo.py
``` 
###crear app autos
### agregar la app en el settings
```python
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'autos',
)
```
### Migrar
```python
python manage.py makemigrations autos
``` 
### Migrar datos
```python
manage.py migrate
``` 
###crear el super usuario
```python
python manager.py createsuperuser
``` 
### Arrancamos el servidor 
```python
python manage.py runserver
``` 
#### Entramos al link que nos da y nos identificamos para asi poder ver la db
