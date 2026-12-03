# Registro de estudiantes

Aplicación de consola en Java para registrar estudiantes, consultar el listado, modificar o eliminar registros por número de documento y generar reportes por semestre.

## Ejecutar en local

Se requiere JDK 19, la versión configurada en el proyecto, y Apache Ant. Desde la raíz:

```sh
ant run
```

También puedes abrir el proyecto Ant en NetBeans y ejecutarlo desde el IDE. La clase principal es [`proyecto1.Proyecto1`](src/proyecto1/Proyecto1.java) y el modelo está en [`Alumno.java`](src/mundo/Alumno.java).

El menú lee y actualiza `data/Reporte.txt` mediante una ruta relativa. Ejecuta desde la raíz y usa datos ficticios al probar las opciones de registro y generación de reportes.
