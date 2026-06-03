# Bitácora técnica de errores

## Datos del estudiante

Nombre: Juan David Rodríguez García
Grupo: __________
Fecha: 16/06/2026
Entorno utilizado: Visual Studio Code
Sistema operativo: Windows 10

## Registro de errores corregidos

| Nº | Error encontrado                             | Mensaje mostrado por Python | Línea o bloque                  | Causa identificada                      | Solución aplicada                    | Cómo verifiqué que funcionó           |
| -: | -------------------------------------------- | --------------------------- | ------------------------------- | --------------------------------------- | ------------------------------------ | ------------------------------------- |
|  1 | Falta de paréntesis en una instrucción print | SyntaxError                 | Bloque de salida                | Error de sintaxis                       | Se agregó el paréntesis faltante     | El script continuó ejecutándose       |
|  2 | Nombre incorrecto de variable                | NameError                   | Bloque de cálculo               | La variable no existía                  | Se corrigió el nombre de la variable | El cálculo se ejecutó correctamente   |
|  3 | Ruta incorrecta del archivo CSV              | FileNotFoundError           | Bloque de carga de datos        | Ruta mal escrita                        | Se corrigió la ruta del archivo      | El CSV se cargó sin errores           |
|  4 | Nombre de columna inexistente                | KeyError                    | Bloque de análisis              | La columna no coincidía con el CSV      | Se utilizó el nombre correcto        | Los datos se procesaron correctamente |
|  5 | Conversión incorrecta de datos numéricos     | ValueError                  | Bloque de cálculos              | Existían valores no válidos             | Se aplicó conversión segura de datos | Los cálculos se completaron           |
|  6 | Error en agrupación de registros             | KeyError                    | Bloque de resumen               | Se agrupaba por una columna inexistente | Se corrigió el campo de agrupación   | Se generó el resumen esperado         |
|  7 | Archivo de salida no encontrado              | FileNotFoundError           | Bloque de exportación           | Carpeta de salida inexistente           | Se creó la carpeta output            | El reporte se generó correctamente    |
|  8 | Error de formato en el reporte final         | TypeError                   | Bloque de generación de reporte | Se concatenaban tipos incompatibles     | Se convirtió el dato a texto         | El archivo se creó sin errores        |

## Reflexión técnica

### 1. ¿Cuál fue el error más difícil de corregir?

El error más difícil fue identificar una columna incorrecta en el archivo CSV, porque el programa se ejecutaba parcialmente antes de mostrar el problema.

### 2. ¿Qué aprendiste sobre lectura de errores en la terminal?

Aprendí a interpretar los mensajes de Python, identificar el tipo de error y localizar la línea exacta donde ocurre el problema.

### 3. ¿Por qué es importante probar después de cada cambio?

Porque permite verificar que la corrección realmente solucionó el problema y evita introducir nuevos errores en otras partes del programa.

### 4. ¿Qué ventaja tiene organizar el proyecto en carpetas?

Facilita la localización de archivos, mejora el mantenimiento del proyecto y permite separar datos, código, reportes y documentación de manera ordenada.
