# Mem Reduct – arreglo de cuelgues

Copia de [Mem Reduct](https://github.com/henrypp/memreduct) v3.5.2 (Henry++, licencia GPL-3.0) con un arreglo para que el programa no se quede en "No responde" al limpiar la memoria.

## Qué cambia

- **La limpieza corre en un hilo aparte.** Antes se hacía en el mismo hilo de la ventana y del ícono, así que el programa se congelaba mientras Windows vaciaba la memoria o volcaba los discos (a veces sin volver nunca, y había que cerrarlo desde el Administrador de tareas).
- **No se encadenan limpiezas.** Si ya hay una en curso, el temporizador, el atajo de teclado o el menú no inician otra.
- **Se saltan las unidades USB, de red y virtuales** al volcar el caché de los discos ("Modified file cache"), porque esas unidades pueden bloquear la operación indefinidamente.

## Descargar el .exe

Entra en la pestaña **Actions**, abre la última ejecución de "Compilar Mem Reduct" y descarga `memreduct-fix-cuelgues-x64` al final de la página. Es la versión portable: descomprime y ejecuta `memreduct.exe` como administrador.

## Créditos

Todo el programa es obra de Henry++ (https://github.com/henrypp/memreduct). Este repositorio solo añade el arreglo descrito arriba y se distribuye bajo la misma licencia GPL-3.0 (ver `LICENSE`).
