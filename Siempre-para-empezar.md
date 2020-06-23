# Siempre para empezar:

### Activar Entorno virtual 
. myvenv/bin/activate

### Actualizar MIGRATIONS
python manage.py makemigrations appBookflix
python manage.py migrate
python manage.py createsuperuser //no lo pongo siempre
python manage.py runserver
