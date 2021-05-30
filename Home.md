# Objetivo
Gestionar un archivo de texto plano (.csv) y extraer su información haciendo uso del lenguaje de programación Python (3.9) y tambien uso de un ORM sql con sqlalchemy
# Herramientas
* Python (3.9)
## Librerías usadas
* sqlalchemy
* numpy
# Procedimiento
## Creación de tablas y base de datos (genera_tablas.py)
1. Se importa desde la librería sqlalchemy todos los módulos necesarios para crear la base de datos, cabe destacar que dentro de sqlalchemy existen varios módulos es por ello que se requiere en algunos casos seleccionar los módulos específicos desde donde se desea importar
> from sqlalchemy import create_engine (para crear el motor de dirección de la base de datos)

> from sqlalchemy.ext.declarative import declarative_base (para declarar la base de datos )

> from sqlalchemy.orm import sessionmaker, relationship (para crear el marcador de la sesión y también poder crear las relaciones entre las tablas)

> from sqlalchemy import Column, Integer, String, ForeignKey (para poder declarar tipos de datos de una base de datos o realciones como el uso de una llave primaria)
2. Se motor y se declara la base de datos
3. Se declaran los objetos por el cual crearemos y posteriormente accederemos a las tablas de la base de datos
4. Se seleccionan sus propiedades como el nombre de la tabla, las relaciones entre tablas y si se desea se usa un método _ __rpr__ _ para representar los datos cuando se deseen extraer
5. Después de crear todas las tablas que se requieren finalmente se crean las clases y sus respectivas propiedades

## Tratamiento de datos (ingresa_datos.py)
1. Se deben importar casi todos los módulos que se usaron _en genera_tablas.py_ además se hará uso de la librería numpy para poder tratarlos posteriormente
2. Se crea el motor donde se declaró la base de datos

