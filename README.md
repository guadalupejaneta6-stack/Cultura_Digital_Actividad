# Cultura_Digital_Actividad
## Introducción

En esta actividad se realiza una pequeña demostración de cómo utilizar una base de datos en Python.
El programa permite:
* Crear una base de datos
* Crear una tabla
* Guardar estudiantes
* Mostrar información almacenada

# Código

# IMPORTAR LIBRERIA
import sqlite3

# CREAR CONEXION
conexion = sqlite3.connect("universidad.db")

# CREAR CURSOR
cursor = conexion.cursor()

# CREAR TABLA
cursor.execute('''
CREATE TABLE IF NOT EXISTS estudiantes(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT,
    carrera TEXT
)
''')
conexion.commit()

# FUNCION PARA AGREGAR ESTUDIANTE

def agregar_estudiante(nombre, carrera):
    cursor.execute('''
    INSERT INTO estudiantes(nombre, carrera)
    VALUES(?, ?)
    ''', (nombre, carrera))

    conexion.commit()

# FUNCION PARA MOSTRAR ESTUDIANTES

def mostrar_estudiantes():
    cursor.execute("SELECT * FROM estudiantes")

    datos = cursor.fetchall()

    for estudiante in datos:
        print(estudiante)

# AGREGAR DATOS
agregar_estudiante("Carlos", "Ingenieria")
agregar_estudiante("Maria", "Medicina")

# MOSTRAR DATOS
mostrar_estudiantes()

# CERRAR CONEXION
conexion.close()


# Explicación del Código

## import sqlite3

Esta línea importa la librería SQLite para poder trabajar con bases de datos en Python.

## Crear conexión

```python
conexion = sqlite3.connect("universidad.db")
```
Aquí se crea la base de datos llamada `universidad.db`.
Si ya existe, Python se conecta automáticamente.

## Crear cursor

```python
cursor = conexion.cursor()
```
El cursor permite ejecutar instrucciones SQL.

## Crear tabla

```python
CREATE TABLE IF NOT EXISTS estudiantes
```
Esta instrucción crea una tabla llamada `estudiantes`.
Los campos son:

* id → identificador del estudiante
* nombre → nombre del estudiante
* carrera → carrera universitaria

## INSERT INTO

```python
INSERT INTO estudiantes(nombre, carrera)
```
Sirve para guardar datos dentro de la tabla.

Los signos `?` ayudan a insertar los valores de forma ordenada.

## SELECT

```python
SELECT * FROM estudiantes
```
Permite mostrar toda la información guardada en la tabla.

## fetchall()

```python
datos = cursor.fetchall()
```
Obtiene todos los registros almacenados.

## Ciclo for

```python
for estudiante in datos:
```
El ciclo recorre cada estudiante y lo muestra en pantalla.

## close()

```python
conexion.close()
```
Cierra la conexión con la base de datos.

# Resultado Esperado

```python
(1, 'Carlos', 'Ingenieria')
(2, 'Maria', 'Medicina')
```
# Conclusión

Este programa demuestra de manera sencilla cómo utilizar SQLite en Python.
Se aplicaron conceptos básicos como:
* funciones,conexión a base de datos,inserción de datos,consultas SQL,ciclos














