Si el usuario ha elegido una opción que necesite abrir y leer un fichero lo primero que hará esta opción será pedirnos el nombre del fichero a analizar, nos lo abrirá en modo lectura y nos indicará si hay algún error al abrir el fichero:
 
![Abrir fichero (2)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/4cbeed20-ec29-4c76-a53c-05142fe831df)

Si hay algún error:

![Error abrir fichero (2)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/6eec81cd-8dd3-40f0-a612-9298b0462ada)

Esto lo hemos implementado con el siguiente codigo:

fflush(stdin);

system("cls"); // Para que no salga el texto anterior al elegir la opción

printf("\nIntroduce el nombre del fichero incluyendo el txt:\n");

gets(nombre);

fentrada = fopen(nombre, "rb");

if (fentrada == NULL) {

printf("Error, no se puede abrir el fichero.\n");

return 0;

}

Lo siguiente que hará el programa será leer los datos implementado para que no lea la cabecera del fichero además de contar el número de registros (datos) que hay dentro del fichero:

// Leer y descartar la cabecera

i=0;

fscanf(fentrada, "%[^\n]%*c", cabecera);

while (fscanf(fentrada, "%s %f %d %d %d", datos[i].parametros, &datos[i].ph, &datos[i].conductividad, &datos[i].turbidez, &datos[i].coliformes) != EOF) {

i++;

}
					
// obtenemos el numero de registros leidos del fichero	
								
numRegistros = i;

Por último pediremos al usuario con cuantos de los datos quiere trabajar(el programa nos indicará cuantos datos tenemos), si tiene por ejemplo 26 fuentes y solo quiere trabajar con 20 el programa cojerá los primeros 20 datos para trabajar con ellos:
  
![Numero de datos (2)](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/f5957398-bdb8-4f02-8d89-18d0e12c08aa)

Código utilizado para esta opción:

do{

system("cls");

printf("Introduce el numero de fuentes:\n");

printf("El numero de datos no debe superar el numero de registros del fichero: %d\n",numRegistros);

scanf("%d", &numDatos);

}while (numDatos > numRegistros); 
