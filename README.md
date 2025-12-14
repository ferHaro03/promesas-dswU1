Simulación de descarga: Se creó una función básica que recibe el parámetro tamaño. Se instanció una Promesa manejando los estados resolve y reject. Mediante una condicional, se validó si el tamaño del archivo era menor o igual a 50; de cumplirse, se ejecuta el resolve, caso contrario, se activa el reject.

Verificación de edad: Siguiendo la estructura del ejercicio anterior, se implementó una validación de edad. Durante el desarrollo, se corrigió un error de sintaxis en el operador de comparación: al intentar usar >= se escribió erróneamente =>, lo cual el intérprete confundía con una arrow function. Se ajustó el operador para realizar la comparación numérica correctamente.

Gestión de inventario: Se definió una función que acepta dos argumentos: producto y cantidad. La lógica interna verifica la disponibilidad contra un objeto de inventario y, mediante condicionales, la promesa devuelve el resultado de éxito o error según el stock disponible.

Validación simple: Se reforzó la lógica básica mediante una función de un solo parámetro. El objetivo fue consolidar el uso de condicionales simples para determinar el flujo hacia resolve o reject.

Autenticación de usuarios: Se introdujo el uso de objetos dentro del flujo de la promesa. A diferencia de ejercicios previos, los objetos de respuesta se instanciaron dentro del ámbito (scope) de la promesa para poder acceder dinámicamente al parámetro usuario recibido por la función, permitiendo retornar credenciales o mensajes de error estructurados.

Transacción financiera: Basado en la lógica de autenticación, este ejercicio valida un monto. Nuevamente, el objeto de respuesta se generó dentro de la promesa para vincular la variable del monto con la respuesta, asegurando que los datos retornados correspondan a la entrada procesada.

Consulta de clima (Ejercicio integrador): Este ejercicio unifica los conceptos previos (funciones, promesas y objetos). Se simuló una "base de datos" de ciudades mediante un objeto global y se estructuraron las respuestas locales dentro de la promesa, logrando una simulación completa de un servicio de consulta API.