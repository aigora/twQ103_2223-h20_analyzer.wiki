Si el usuario ha elegido una opción que necesite abrir y leer un fichero lo primero que hará esta opción será pedirnos el nombre del fichero a analizar, nos lo abrirá en modo lectura y nos indicará si hay algún error al abrir el fichero:
 
![Abrir fichero (2)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/4cbeed20-ec29-4c76-a53c-05142fe831df)

Si hay algún error:

![Error abrir fichero (2)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/6eec81cd-8dd3-40f0-a612-9298b0462ada)

Esto lo hemos implementado con el siguiente codigo:

![Captura de pantalla (12)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/0e545d59-277b-45c2-a721-e6c8002cff10)

Lo siguiente que hará el programa será leer los datos, programado para que no lea la cabecera del fichero, además de contar el número de registros (datos) que hay dentro del fichero:

// Leer y descartar la cabecera

![Captura de pantalla (14)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/a7f1b8ce-c8e8-4355-a534-baec7b42ada6)

Por último pediremos al usuario con cuantos de los datos quiere trabajar(el programa nos indicará cuantos datos tenemos), si tiene por ejemplo 26 fuentes y solo quiere trabajar con 20 el programa cojerá los primeros 20 datos para trabajar con ellos:
  
![Numero de datos (2)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/f5957398-bdb8-4f02-8d89-18d0e12c08aa)

Código utilizado para esta opción:

![Captura de pantalla (17)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/125b9e84-b902-406d-a30f-b12cebfc9558)

