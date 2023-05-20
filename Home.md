# Estrategia
La estrategia utilizada para escribir pruebas automatizadas se basó en diferentes enfoques dependiendo de los escenarios a validar.

## Pool de datos A-priori
En primer lugar, para los escenarios en los que se necesitaba validar los límites superiores e inferiores de las entradas, se optó por realizar pruebas A-priori. Esto implicó generar archivos JSON utilizando Mockaroo. Estos archivos se crearon con los valores límite y se almacenaron junto con los archivos de pruebas. De esta manera, se pudo verificar si el sistema respondía correctamente ante los límites establecidos.

## Pool de datos (pseudo) aleatorio dinámico
En segundo lugar, para los escenarios en los que se quería validar el soporte o restricción de una variedad de entradas, tales como soportar caracteres especiales, se optó por realizar pruebas dinámicas utilizando el API de Mockaroo. Esta opción permitió generar diferentes combinaciones de datos de prueba de manera automática y validar cómo el sistema respondía ante ellas. Esto fue especialmente útil para asegurar que el sistema podía manejar una amplia gama de casos.

## Aleatorio
Por último, para los escenarios en los que se buscaba validar el correcto funcionamiento de cada funcionalidad de Ghost, se optó por pruebas aleatorias utilizando Faker. Al utilizar esta herramienta, se crearon datos ficticios y se ejecutaron pruebas con ellos para verificar que todas las funcionalidades del sistema respondían adecuadamente.

# Incidencias
A medida que se encontraban incidencias de error en la plataforma Ghost, se crearon incidencias en GitHub. Se identificaron dos tipos diferentes de incidencias durante el proceso. El primero de ellos fue cuando las pruebas no fallaban, pero se evidenciaba algo erróneo en la plataforma. Estas incidencias ayudaron a identificar áreas de mejora o posibles problemas en la interfaz o el comportamiento del sistema. El segundo tipo de incidencia fue cuando las pruebas fallaban debido a un error específico de Ghost. Estas incidencias permitieron identificar errores en el sistema que requerían corrección para asegurar un funcionamiento adecuado.