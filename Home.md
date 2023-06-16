Welcome to the twQ103_2223-h20_analyzer wiki!

Al abrir nuestro proyecto el usuario con lo primero que se encontrará será un mensaje de bienvenida y un menú de opciones:

![Menú de opciones](https://github.com/aigora/twQ103_2223-h20_analyzer/assets/82943512/65558d1d-6a7d-40a8-91a7-aa7745148efe)

El código utilizado para crear este menú de opciones lo hemos añadido dentro del int main usando un bucle do:

 do {
        printf("____Bienvenido al menu de opciones de H20_ANALYZER____\n\n\n");
        printf("Escoja una de las siguientes opciones introduciendo el numero:\n");
	printf("1-Calculos estadisticos\n2-Comparar parametros\n3-Crear fichero de datos\n4-Salir\n\n");
	scanf("%d", &opcion);

Con ese bucle nuestra opción se guardará y nos llevará a la opción que hayamos elegido.  
