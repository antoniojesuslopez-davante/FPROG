# Bucles while y do-while en Java

**2.º de SMR · Fundamentos de Programación · 60 minutos · Visual Studio Code**

Al terminar podrás predecir cuántas veces se ejecuta un bucle, elegir entre `while` y `do-while`, y comprobar que el programa termina cuando corresponde.

## Índice

- [Plan de la sesión](#plan-de-la-sesión)
- [Preparación en VS Code](#preparación-en-vs-code)
- [Cómo funcionan los bucles](#cómo-funcionan-los-bucles)
- [Casos de uso](#casos-de-uso)
- [Errores típicos](#errores-típicos)
- [Ejemplos guiados](#ejemplos-guiados)
- [Batería de entrenamiento](#batería-de-entrenamiento)
- [Comprobación final](#comprobación-final)

## Plan de la sesión

| Minutos | Actividad | Comprobación |
| --- | --- | --- |
| 0–5 | Preparar el entorno y lanzar la pregunta «¿Qué pasa si la condición ya es falsa al empezar?» | Anota una predicción para cada bucle. |
| 5–15 | Explicar la sintaxis y seguir la traza de un contador. | Explica cuándo se comprueba la condición y qué dato cambia. |
| 15–30 | Ejecutar juntos los dos ejemplos guiados. | Comprueba los casos de cero vueltas y de una sola vuelta. |
| 30–52 | Resolver los retos 1, 2 y 3 individualmente. | Ejecuta los casos de prueba indicados. |
| 52–57 | Corregir el fallo del reto 4 en parejas. | Explica el fallo y prueba un valor válido en cada extremo. |
| 57–60 | Resolver la comprobación final. | Justifica la elección del bucle en una frase. |

## Preparación en VS Code

Abre una carpeta para la sesión y comprueba el JDK desde la terminal integrada (`Terminal → Nuevo terminal`).

```text
java -version
javac -version
```

Guarda cada ejemplo en un archivo con el mismo nombre que su clase pública, por ejemplo `CuentaAtras.java`. Con la extensión de Java configurada, puedes usar **Run** encima de `main`. También puedes compilar y ejecutar desde la terminal, situándote en la carpeta del archivo.

```text
javac CuentaAtras.java
java CuentaAtras
```

Para los ejemplos con `Scanner`, escribe los datos en la terminal y pulsa Intro después de cada valor. Durante la sesión puedes asumir que se introducen números enteros.

## Cómo funcionan los bucles

Los dos bucles repiten un bloque mientras la condición sea `true`. Cuando la condición es `false` en el momento de comprobarla, el programa continúa después del bucle.

| Bucle | Momento de comprobar la condición | Mínimo de vueltas |
| --- | --- | --- |
| `while` | Antes de ejecutar el cuerpo | 0 |
| `do-while` | Después de ejecutar el cuerpo | 1 |

**`while`**. Inicializa el contador antes de entrar y actualízalo dentro del cuerpo.

```java
int numero = 3;
while (numero > 0) {
    System.out.println(numero);
    numero--;
}
```

| Valor al comprobar | ¿`numero > 0`? | Acción |
| --- | --- | --- |
| 3 | Sí | Imprime 3 y baja a 2. |
| 2 | Sí | Imprime 2 y baja a 1. |
| 1 | Sí | Imprime 1 y baja a 0. |
| 0 | No | Sale del bucle. |

**`do-while`**. Coloca la condición al final, con punto y coma.

```java
int numero = 0;
do {
    System.out.println(numero);
    numero--;
} while (numero > 0);
```

Imprime `0` una vez. Al comprobar la condición, `numero` ya vale `-1`. Si aplicas el primer bucle con `numero = 0`, obtienes cero impresiones.

## Casos de uso

| Situación | Bucle | Por qué |
| --- | --- | --- |
| Procesar un contador de tareas pendientes | `while` | Puede haber cero tareas al comenzar. |
| Acumular importes hasta introducir `0` | `while` | El primer dato puede ser la señal de fin. |
| Pedir una opción dentro de un rango | `do-while` | Hay que pedir al menos un dato antes de comprobarlo. |
| Mostrar un menú hasta elegir «Salir» | `do-while` | El menú debe aparecer como mínimo una vez. |

## Errores típicos

| Error | Qué ocurre | Cómo corregirlo |
| --- | --- | --- |
| Olvidar `numero--` en la cuenta atrás | Si empieza por encima de cero, la condición sigue siendo verdadera. | Actualiza `numero` dentro del bucle. Si se queda ejecutando en la terminal, pulsa `Ctrl+C`. |
| Escribir `while (numero > 0);` antes de las llaves | El punto y coma crea un cuerpo vacío. Si la condición sigue siendo verdadera, el programa queda atascado. | Quita ese punto y coma en el `while` inicial. |
| Omitir el `;` final de `do-while` | El compilador indica un error de sintaxis. | Termina con `} while (condicion);`. |
| Usar `numero < 5` para imprimir del 1 al 5 | La última cifra que se imprime es 4. | Usa `numero <= 5` y prueba el límite. |
| Escribir `opcion < 1 && opcion > 3` para detectar un valor fuera de 1 a 3 | La condición es falsa para cualquier entero. | Usa `opcion < 1 \|\| opcion > 3`. |
| Declarar `opcion` dentro del bloque `do` | La condición al final queda fuera del ámbito de la variable. | Declara `opcion` antes del `do` y asígnale el valor dentro. |

## Ejemplos guiados

### A. Cuenta atrás con while

Guarda el código como `CuentaAtras.java`. Antes de ejecutar, predice qué se imprime con 3 tareas. Después cambia el valor inicial a 0 y comprueba la diferencia.

```java
public class CuentaAtras {
    public static void main(String[] args) {
        int pendientes = 3;
        while (pendientes > 0) {
            System.out.println("Pendientes: " + pendientes);
            pendientes--;
        }
        System.out.println("Cola vacia");
    }
}
```

Con `3` aparecen `Pendientes: 3`, `Pendientes: 2` y `Pendientes: 1`, seguidos de `Cola vacia`. Con `0` solo aparece `Cola vacia`.

### B. Elegir un puesto con do-while

Guarda el código como `ElegirPuesto.java`. Identifica la línea que lee un nuevo dato en cada vuelta y traduce la condición a una frase.

```java
import java.util.Scanner;

public class ElegirPuesto {
    public static void main(String[] args) {
        try (Scanner teclado = new Scanner(System.in)) {
            int puesto;
            do {
                System.out.print("Elige un puesto (1-3): ");
                puesto = teclado.nextInt();
            } while (puesto < 1 || puesto > 3);
            System.out.println("Puesto elegido: " + puesto);
        }
    }
}
```

| Introduce estos datos por orden | Resultado esperado |
| --- | --- |
| `2` | Pide el dato una vez y confirma el puesto 2. |
| `0`, `4`, `3` | Pide el dato tres veces y confirma el puesto 3. |
| `1` | Acepta el límite inferior en el primer intento. |

## Batería de entrenamiento

### 1. Inventario de equipos · 5 min

Con `while`, lista los equipos del aula desde `PC-1` hasta `PC-5`, uno por línea. Usa una variable `total` con valor inicial `5`. Al final imprime cuántos equipos se han listado.

- Prueba con `total = 5`. Deben aparecer los cinco equipos y el mensaje `Total listado: 5`.
- Prueba con `total = 0`. Solo debe aparecer `Total listado: 0`.
- Pista: si el contador empieza en 1 y aumenta tras cada equipo, al salir puedes calcular cuántos has listado a partir de ese contador.

### 2. Recuento de incidencias · 8 min

Lee con `Scanner` el número de incidencias registradas cada día. Acumula los enteros positivos con `while`. La entrada `0` indica que se ha acabado y queda fuera del recuento de días. Para este reto se introducirán únicamente enteros mayores o iguales a cero. Imprime cuántos días se registraron y la suma de incidencias.

- `3`, `2`, `0` → 2 días y 5 incidencias.
- `0` → 0 días y 0 incidencias.
- Pista: lee el primer número antes de entrar y el siguiente al final de cada vuelta.

### 3. Menú de soporte · 9 min

Muestra con `do-while` un menú con `1. Ver estado`, `2. Ver ayuda` y `0. Salir`. La opción 1 muestra `Sistema operativo`, la 2 muestra `Revisa las conexiones` y cualquier otro valor distinto de 0 muestra `Opcion incorrecta`. Al salir, imprime `Fin del programa`.

- `1`, `9`, `2`, `0` → el menú aparece cuatro veces y se ven los dos mensajes, el aviso de opción incorrecta y el mensaje final.
- `0` → el menú aparece una vez y el programa termina.
- Pista: dentro del cuerpo usa `if` y `else if`. La condición final depende de la opción de salida.

### 4. Clínica de errores · 5 min

En `ElegirPuesto.java`, cambia temporalmente `||` por `&&`. Predice qué ocurrirá al introducir `4`, ejecútalo y corrige el fallo. Comprueba en ejecuciones separadas que `1` y `3` se aceptan al primer intento y que la secuencia `4`, `2` pide el puesto dos veces.

### Ampliación si terminas antes

Añade al menú de soporte un contador de opciones incorrectas. Al elegir `0`, imprime el total. Con `7`, `-1`, `2`, `0` debes obtener dos opciones incorrectas.

## Comprobación final

1. Si `pendientes` vale `0`, ¿cuántas veces entra en el `while` del ejemplo A?
2. ¿Qué bucle usarías para pedir un número del 1 al 10 hasta que sea válido? Justifica tu elección y escribe la condición de repetición.
3. En el reto 2, ¿qué lectura hace posible que el bucle termine?

<details>
<summary>Respuestas para revisar después de intentarlo</summary>

1. Cero veces. La condición es falsa antes de la primera vuelta.
2. `do-while`. Hay que pedir un dato al menos una vez. Se repite mientras `numero < 1 || numero > 10`.
3. La lectura dentro del cuerpo permite actualizar el dato. Cuando el valor leído es `0`, la siguiente comprobación hace que el programa salga del bucle.

</details>
