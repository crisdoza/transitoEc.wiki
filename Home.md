# Comandos

### Actualizamos el sistema 
```python
sudo apt-get
``` 

### instalamos 
```python
sudo apt-get install postgresql
``` 
### instalo el servidor de postgres
```python
sudo apt-get install postgresql-server-dev-9.3
``` 
### entro a psql
```python
sudo -u postgres psql
``` 
### creacion de una base en postgres
```python
create database prueba-base witg owner=postgres;
psql - h localhost -U postgres prueba-base

```
```python
sudo apt-get
``` 
### instalo el pip
```python
sudo apt-get
``` 
`sudo easy_intall pip`

####Con la pip instalamos las librerias de python
```python
sudo apt-get
``` 

Sql BASE DE DATOS
```python
sudo apt-get
``` 
https://www.dropbox.com/s/m14hbq5iavl40na/base-respaldo.sql?dl=0

Crear tablas e importar datos
```python
sudo apt-get
``` 
psql -U postgres -W -h localhost base_transito < base-respaldo.sql

Entras a la base de datos
psql -h localhost -U postgres base_transito

```python
sudo apt-get
``` 
# Muestra las tablas de la db
```python
\d
``` 

Virtualenv
# crear un entorno
```python

``` 


###entramos al entorno
###importar .sql a una base de datos
```python
sudo apt-get
``` 
psql -U postgres -W -h localhost base_transito < /home/salae/Escritorio/misentornos/DB/base-respaldo.sql 

```python
sudo apt-get
``` 
psql
\password postgres 

#cambiamos clave de un usuario
```python
sudo apt-get
``` 
create database base_transito with owner=cristian;

###Entrar a la base

```python
sudo apt-get
``` 
psql -h localhost -U postgres base_transito
 

```python
sudo apt-get
``` 
#ver datos
select * from vehiculos;

###Dentro del entorno
#ver datos
```python
sudo apt-get
``` 
django-admin startproject transito_ec

###Configurar el settings
```python
sudo apt-get
``` 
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

###Integracion de la base de datos a mi modelo
```python
sudo apt-get
``` 
python manage.py inspectdb > mimodelo.py
###crear app autos
###poner datos de mimodelo en autos

### agregar la app en el settings
``` [python]
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'autos',
)
```python
sudo apt-get
``` 
`python manage.py makemigrations autos`

###Migrar datos
```python
sudo apt-get
``` 
`manage.py migrate`

###createsuperuser
```python
sudo apt-get
``` 
`python manager.py createsuperuser`

### Corremos 
```python
sudo apt-get
``` 
`python manage.py runserver`

### Entramos al link que nos da y ponemos user y contraseña y podemos ver la base 
