# Programación de adivinanza de palabras TUMO

## Introducción al proyecto 

Este proyecto consiste en el desarrollo de un juego web interactivo de adivinanza de palabras (estilo "Ahorcado"). El objetivo del jugador es descubrir el nombre oculto de un personaje ingresando letras y números mediante el teclado antes de quedarse sin intentos disponibles. Si bien el ejemplo es con personajes de starwars, no necesariamente deben seguir la misma temática, pudiendo adaptarlo a cualquier otra.

El proyecto está estructurado en distintos archivos:
* **`index.html`**: Contiene la estructura visual de la interfaz (contadores, botones de control, imagen oculta y espacios para las letras).
* **`personajes.js`**: Base de datos en formato de arreglo de objetos con la información de cada personaje.
* **`lib.js`**: Capa de interacción con el usuario (captura de teclado) y manipulación directa del DOM.
* **`app.js`**: Lógica central del juego, control de estados, reglas y validaciones.

---

## Librería base (funciones a utilizar )

El archivo `lib.js` actúa como puente entre la lógica del juego y la interfaz gráfica, encargándose además de capturar las pulsaciones de teclado (`onkeydown` para códigos ASCII entre 48 y 90, cubriendo letras de la A a la Z en mayúscula y números del 0 al 9) y enviarlas a `recibeLetra(letra)`.

### Definición
- **`inicializar()`**: Restablece la interfaz al comenzar una partida. Actualiza en pantalla el número inicial de intentos, coloca la imagen incógnita por defecto (`img/senorx.jpg`), dibuja los guiones bajos (`_`) correspondientes a la longitud de la palabra y limpia cualquier mensaje previo de victoria o derrota.
- **`mostrarVictoria()`**: Muestra la palabra completa descubierta, despliega el mensaje `"¡GANASTE!"` en el contenedor de resultados y reemplaza la imagen incógnita por la fotografía real del personaje (`palabra.imagen`).
- **`mostrarDerrota()`**: Fija el contador de intentos restantes en `0` en la interfaz y muestra el mensaje `"¡PERDISTE!"`.
- **`mostrarStatus()`**: Actualiza dinámicamente en pantalla los intentos restantes y el progreso actual de las letras adivinadas tras cada turno válido o fallido.
- **`mostrarPista()`**: Muestra en pantalla el texto de ayuda asociado al personaje (`palabra.pista`) y penaliza al jugador restándole `1` intento disponible.

---

## Desarrollo del proyecto

### Etapa 0: Explicación técnica del funcionamiento del juego (estructuras y lógica principal)

El juego funciona bajo un ciclo dirigido por eventos:
1. **Selección y ocultamiento:** Al iniciar, se elige un personaje al azar y se genera un arreglo paralelo de guiones bajos (`_`) con la misma longitud que su nombre.
2. **Entrada de datos:** Cada vez que el usuario presiona una tecla alfanumérica, `lib.js` captura el evento, extrae el carácter y ejecuta la función principal de validación en `app.js`.
3. **Validación por recorrido:** Se compara el carácter ingresado contra cada posición de la cadena de texto del nombre del personaje. Si hay coincidencias, se revelan en sus posiciones exactas; si no hay ninguna, se descuenta un intento.
4. **Evaluación de estado:** Al finalizar cada turno, se verifica si el jugador completó el nombre (victoria), si sus intentos llegaron a cero (derrota) o si la partida continúa.

### Etapa 1: desarrollo de los objetos para los personajes.

En el archivo `personajes.js` se define la variable global `personajes`, la cual almacena un **arreglo de objetos**. Cada objeto representa un personaje jugable y cuenta con las siguientes propiedades:
* **`nombre`** *(String)*: Nombre del personaje escrito en mayúsculas y sin espacios (ej. `"OBIWAN"`, `"YODA"`, `"ANAKIN"`, `"CHEWBACCA"`, `"R2D2"`, `"C3PO"`), facilitando la comparación directa con los códigos de teclado.
* **`imagen`** *(String)*: Ruta relativa hacia la imagen que se revelará al ganar (ej. `"img/personaje.jpg"`).
* **`pista`** *(String)*: Texto descriptivo que sirve como ayuda para el jugador.
* **`definida_por_usuario`** *(Boolean)*: Bandera de control para identificar si el personaje fue cargado por defecto o creado dinámicamente.
* **`ya_jugada`** *(Boolean)*: Bandera de control destinada a registrar si el personaje ya apareció en una partida previa.

### Etapa 2: Programación (declaración de las variables globales.)

En la cabecera de `app.js` se declaran tres variables globales sin inicializar para mantener el estado de la partida accesible desde cualquier función:
* **`let palabra`**: Almacenará el objeto completo del personaje seleccionado aleatoriamente en la partida actual.
* **`let intentosRestantes`**: Llevará el conteo numérico de las oportunidades disponibles del jugador.
* **`let letrasRespondidas`**: Funcionará como un arreglo de caracteres donde se irán guardando los guiones bajos iniciales y las letras acertadas en sus respectivos índices.

### Etapa 3: programación de la inicialización del juego 

La función `iniciarJuego()` se ejecuta al presionar el botón *"Iniciar Juego"* en el HTML y realiza cuatro tareas secuenciales:
1. Establece `intentosRestantes = 5` y vacía el arreglo `letrasRespondidas = []`.
2. Selecciona un personaje al azar utilizando `Math.floor(Math.random() * personajes.length)` como índice sobre el arreglo `personajes`.
3. Utiliza un ciclo `for` que recorre la longitud de `palabra.nombre.length` para llenar cada posición de `letrasRespondidas` con un guion bajo (`"_"`).
4. Invoca a `inicializar()` (de `lib.js`) para reflejar este estado inicial en el navegador.

### Etapa 4: programación de la función que recibe las letras 

La función `recibeLetra(letra)` gestiona cada turno del jugador mediante los siguientes pasos:
1. Declara una bandera booleana `let restarIntento = true`.
2. Recorre con un bucle `for` cada carácter de `palabra.nombre`. Si `palabra.nombre[i] === letra`, asigna esa letra en `letrasRespondidas[i]` y cambia `restarIntento = false`.
3. Si al terminar el recorrido `restarIntento` sigue siendo `true`, ejecuta `intentosRestantes--`.
4. Convierte el arreglo `letrasRespondidas` a una cadena de texto mediante `.join("")` y evalúa las condiciones de fin de juego:
   * Si la cadena coincide con `palabra.nombre`, llama a `mostrarVictoria()`.
   * De lo contrario, si `intentosRestantes < 1`, llama a `mostrarDerrota()`.
   * En cualquier otro caso, llama a `mostrarStatus()` para continuar jugando.

### Etapa 5: Testeo

Para verificar el correcto funcionamiento de la aplicación, se deben realizar las siguientes pruebas funcionales:
* **Inicio y reinicio:** Comprobar que al pulsar *"Iniciar Juego"* los intentos vuelvan a `5`, aparezca la imagen incógnita y la cantidad de guiones coincida con el personaje elegido, incluso si se reinicia a mitad de una partida.
* **Reconocimiento de caracteres alfanuméricos:** Validar que funcionen tanto letras (`A-Z`) como números (`0-9`), indispensable para personajes como `R2D2` y `C3PO`, y que letras repetidas en un mismo nombre (como la `"A"` en `ANAKIN` o la `"C"` en `CHEWBACCA`) se revelen simultáneamente.
* **Descuento de intentos y pistas:** Verificar que una letra incorrecta reste `1` intento, y que el botón *"Mostrar Pista"* despliegue el texto de ayuda y descuente `1` intento adicional.
* **Condiciones de cierre:** Confirmar que al completar la palabra se revele la imagen y el mensaje de victoria, y que al llegar a `0` intentos se muestre el mensaje de derrota.