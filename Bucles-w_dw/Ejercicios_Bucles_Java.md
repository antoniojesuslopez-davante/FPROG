# Cuaderno de práctica · Bucles en Java

**2.º SMR · Fundamentos de Programación**

Durante la sesión empieza por el ejercicio 1 y continúa con el 2 si tienes tiempo. Los demás son para practicar a tu ritmo. Crea una clase con `main` por ejercicio (por ejemplo, `Ejercicio01.java` y `public class Ejercicio01`). Usa `while` o `do-while`. Cuando el enunciado permita elegir, anota en un comentario por qué te interesa comprobar la condición antes o después de la primera vuelta. En las entradas numéricas puedes suponer que el usuario escribe enteros.

## Para la sesión

### 1. Turno de equipos

Usa while para mostrar una línea por equipo, del 1 al 5, con el formato «Equipo 1».

**Prueba de control.** Deben aparecer cinco líneas. La última será «Equipo 5».

### 2. Prioridad de incidencia

Usa do-while para pedir una prioridad entera del 1 al 3 hasta que sea válida. Muestra la prioridad aceptada.

**Prueba de control.** Con 0, 4 y 2, pregunta tres veces y acepta 2.

## Entrenamiento básico

### 3. Cola de impresión

Lee una cantidad de trabajos (entero ≥ 0). Mientras queden trabajos, retira uno y muestra cuántos quedan.

**Prueba de control.** Con 3 muestra 2, 1, 0. Con 0 no retires ninguno.

### 4. Puertos pares

Lee un límite positivo y muestra los pares desde 2 hasta ese límite incluido.

**Prueba de control.** Con 7 muestra 2, 4, 6. Con 1 no aparece ningún número.

### 5. Tabla de multiplicar

Lee un entero y genera sus productos por los factores del 1 al 10, indicando el factor en cada línea.

**Prueba de control.** Con 7, la última línea representa 7 × 10 = 70.

### 6. Copias acumuladas

Suma los tamaños enteros de tres archivos en MB y muestra el total después de cada lectura.

**Prueba de control.** Con 8, 12 y 5 muestra 8, 20 y 25 MB.

### 7. Repite la operación

Muestra «Diagnóstico realizado» y pregunta si se desea repetir (1 para sí, 0 para terminar). Supón respuestas válidas.

**Prueba de control.** Con 1, 1 y 0 se realizan tres diagnósticos.

## Contadores, acumuladores y validación

### 8. Lecturas hasta cero

Lee consumos positivos en vatios. El valor 0 termina la captura. Muestra suma y cantidad de lecturas positivas.

**Prueba de control.** Con 10, 25 y 0 obtienes 35 W y 2 lecturas. Con 0 obtienes dos ceros.

### 9. Umbral de temperatura

Lee seis temperaturas enteras. Cuenta cuántas superan los 70 grados.

**Prueba de control.** Con 68, 70, 71, 72, 70 y 80 el resultado es 3.

### 10. Mayor latencia

Lee latencias enteras no negativas hasta recibir −1. Muestra la mayor o un aviso si no hay mediciones.

**Prueba de control.** Con 14, 28, 12 y −1 obtienes 28. Con −1 aparece el aviso.

### 11. Media de notas

Lee notas enteras de 0 a 10 hasta recibir −1. Descarta las demás y muestra la media con decimales si hay notas válidas.

**Prueba de control.** Con 6, 12, 9 y −1 obtienes 7,5. Si solo introduces −1, indica que faltan datos.

### 12. Batería

Parte de un porcentaje entero entre 1 y 100. Cada ciclo consume 7 puntos. Muestra la carga restante sin bajar de cero.

**Prueba de control.** Con 15 muestra 8, 1 y 0.

### 13. Confirmación doble

Pide dos números de inventario enteros positivos. Si no coinciden o alguno no es positivo, vuelve a pedir ambos.

**Prueba de control.** Con las parejas (4, 5), (0, 0) y (8, 8) se confirma 8.

### 14. Tres intentos

Permite hasta tres intentos para acertar el código ficticio 314. Detente al acertar o al agotar los intentos.

**Prueba de control.** Con 111 y 314 concede acceso en el segundo intento. Con tres fallos muestra «Intentos agotados».

## Retos de ampliación

### 15. Capacidad de un USB

Empieza con 100 MB libres. Lee tamaños positivos hasta que se introduzca 0 o se llene el dispositivo. Si un archivo no cabe, recházalo y sigue. Informa del espacio libre.

**Prueba de control.** Con 65, 50, 20 y 0 quedan 15 MB.

### 16. Menú de incidencias

Repite un menú con 1 para abrir una incidencia, 2 para ver cuántas hay y 0 para salir. Avisa de las opciones desconocidas.

**Prueba de control.** Con 1, 1, 9, 2 y 0 aparece un aviso y el recuento es 2.

### 17. Racha de fallos

Lee resultados enteros (1 correcto, 0 fallo) hasta detectar tres fallos consecutivos. Indica cuántos resultados has leído.

**Prueba de control.** Con 0, 0, 1, 0, 0 y 0 termina tras seis lecturas.

### 18. Dígitos de un identificador

Lee un entero no negativo y cuenta sus dígitos mediante divisiones enteras sucesivas entre 10, sin convertirlo a texto.

**Prueba de control.** 8020 tiene cuatro dígitos y 0 tiene uno.

### 19. Objetivo de ahorro

Lee un objetivo positivo en euros. Pide aportaciones enteras hasta alcanzarlo. Ignora importes menores o iguales a cero. Informa de cuántas aportaciones válidas se hicieron y cuánto sobró.

**Prueba de control.** Para un objetivo de 50 y aportaciones de 20, −5 y 35, hay 2 válidas y sobran 5 €.

### 20. Puesto de soporte

Empieza con cero avisos. Repite un menú para abrir, atender, consultar pendientes o salir. Solo puedes atender si hay avisos pendientes. Al salir, muestra cuántos atendiste.

**Prueba de control.** Abre dos, atiende tres veces y sal. Debes registrar dos atendidos y avisar una vez de que la cola está vacía.
