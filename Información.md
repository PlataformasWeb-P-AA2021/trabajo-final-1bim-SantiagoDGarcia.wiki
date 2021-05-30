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
2. Se crea el motor donde se declaró la base de datos y además se hace uso del metodo _sessionmaker(bind=)_ con el objetivo de direccionar a que base de datos queremos hacer uso, en este caso para ingresar la informacion del archivo plano
3. Se hace uso del método _open_ de python para abrir el archivo y además se lo codifica para formato utf-8
4. Se hace uso de las funciones anónimas (labmda) por el cual en primer lugar formaremos una lista en la que se separa cada línea del archivo mediante un caracter especial, en este caso "|"
5. Se filtra la lista anterior creada para eliminar el encabezado de la misma
6. Ya que es un archivo de texto plano al final se añade "\n" lo cual perjudica a la informacion, es por ello que con uso de otra función anónima se elimina mediante _replace_ dicho caracter y se almacena esta informacion en una nueva lista _limpia_

## Ingreso de la información de provincias (ingresa_provincias.py)
1. Se importa todo el contenido ingresa_datos.py mediante el cual ya se realizo el tratamiento de datos, en las variables data y limpia
2. Debido a que las provincias se repiten por cada establecimiento del texto plano, se necesitan obtener la informacion de cada provincia solo una ves para poder normalizar la información, es por ello que mediante un for se guarda en una lista solo los valores de la misma (id- nombre provincia)
3. Se uso de numpy ya que mediante su funcion _unique()_se pueden extraer los arrays únicos de la misma y de esta forma obtenemos las provincias existentes dentro de la variable provincias
4. Finalmente se hace uso de un ciclo repetitivo en el cual por cada provincia que exista en la lista que tratamos (provincias) se añadirá gracias al marcador de session un objeto provincia con sus respectiva informacion
5. Guardamos los cambios con el uso del marcador de session de la base de datos y con la función _commit()_

## Ingreso de la información de cantones y parroquias (ingresa_cantones.py, ingresa_parroquias.py)
1. Se importa todo el contenido ingresa_datos.py mediante el cual ya se realizo el tratamiento de datos, en las variables data y limpia
2. Debido a que los cantones o parroquias se repiten por cada establecimiento del texto plano, se necesitan obtener la información de cada cantón o parroquia solo una ves para poder normalizar la información, es por ello que mediante un for se guarda en una lista solo los valores de la misma (id- nombre cantón, nombre provincia) o en el caso de ingresa_parroquias (id- nombre parroquia, nombre cantón)
3. Se uso de numpy ya que mediante su función _unique()_se pueden extraer los arrays únicos de la misma y de esta forma obtenemos los cantones o parroquias existentes dentro de una variable
4. Se realiza una consulta con el fin de obtener la información de provincias y su PK y poder relacionarla como FK dentro de Cantón, en el caso de ingresa_parroquia.py se hace exactamente lo mismo pero con los valores de los cantones a los que pertenecen las mismas
5. Se itera para comparar el nombre de las provincias obtenidos en la consulta(llaves) con el nombre de provincia que se encuentra en la lista cantones, si son iguales, se introduce el id de esa provincia(i.id) en la creación del cantón

## Ingreso de la información de establecimientos (ingresa_establecimientos.py)
1. Se importa todo el contenido ingresa_datos.py mediante el cual ya se realizo el tratamiento de datos, en las variables data y limpia
2. Al igual que en anteriores archivos, se realiza una consulta en el cual se desea obtener específicamente la información de el nombre de la provincia y su id dentro de la base de datos
3. Se realiza doble ciclo repetitivo en el cual por cada línea en la data, se itera para comparar el nombre de las parroquias obtenidos en la consulta(llaves) con el nombre de parroquias que se encuentra en la lista data, además de comparar su id, si son iguales, se introduce el id de esa parroquia(i.id) en la creación del Establecimiento

# Ejecución
Para realizar correctamente el guardado de información y el tratamiento del mismo, se ejecutan de esta manera los archivos py:
1. genera_tablas.py
2. ingresa_provincias.py
3. ingresa_cantones.py
4. ingresa_parroquias.py
5. ingresa_establecimientos.py

# Comprobación de integridad de los datos
Se puede corroborar la correcta carga de datos mediante la ejecución de las consultas en ORM haciendo uso de los archivos:
* consulta1.py
* consulta2.py
* consulta3.py
* consulta4.py
* consulta5.py


