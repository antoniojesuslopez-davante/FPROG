# Bucles en Java · Guía de clase
**2.º SMR · Fundamentos de Programación · 60 minutos**

Al terminar podrás predecir cuántas veces se ejecuta un bloque y escribir un programa que siga pidiendo un dato hasta que sea válido.

## Minutos 0–5 · Prepara VS Code

Abre una carpeta llamada `BuclesJava` con **Archivo → Abrir carpeta**. Crea dentro `CuentaAtras.java`. Usaremos un JDK y el soporte de Java que utilizas en clase. Guarda cada programa y pulsa **Run** encima de `main`. Cuando el programa te pida un dato, escríbelo en el terminal integrado y pulsa Intro.

También puedes ejecutar desde el terminal de esa carpeta:

```sh
javac CuentaAtras.java
java CuentaAtras
```

## Minutos 5–20 · Cuenta atrás con while

Un bucle repite un bloque de instrucciones. En un `while`, Java comprueba la condición **antes de cada vuelta**. Si es verdadera, ejecuta el bloque y vuelve a comprobarla. Si es falsa, continúa después de la llave de cierre.

Copia este programa. Antes de ejecutarlo, apunta qué números esperas ver y si aparecerá el cero.

```java
public class CuentaAtras {
    public static void main(String[] args) {
        int segundos = 3;
        while (segundos > 0) {
            System.out.println(segundos);
            segundos--;
        }
        System.out.println("Inicio");
    }
}
```

Ejecuta y compara tu predicción con esta traza. Cada fila representa una comprobación.

| segundos al comprobar | ¿segundos > 0? | Salida del bloque | segundos tras la vuelta |
|---:|---|---|---:|
| 3 | Sí | 3 | 2 |
| 2 | Sí | 2 | 1 |
| 1 | Sí | 1 | 0 |
| 0 | No | Ninguna | — |

Después aparece `Inicio`. La instrucción `segundos--` resta uno. Identifica las tres piezas en tu código: **valor inicial**, **condición** y **actualización**. Cambia el valor inicial a 0 y ejecuta. Luego usa 3 como valor inicial y cambia la condición a `segundos >= 0`. ¿Qué cambio hace que se imprima el cero?

## Minutos 20–35 · Valida una opción con do-while

Para elegir un equipo del aula necesitas leer una primera respuesta antes de decidir si hay que repetir la pregunta. Un `do-while` ejecuta primero el bloque y evalúa la condición al final. Por tanto, el bloque se ejecuta al menos una vez.

Crea `ElegirEquipo.java` y escribe este programa:

```java
import java.util.Scanner;

public class ElegirEquipo {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);
        int equipo;
        do {
            System.out.print("Elige un equipo del 1 al 5: ");
            equipo = teclado.nextInt();
        } while (equipo < 1 || equipo > 5);
        System.out.println("Has elegido el equipo " + equipo);
        teclado.close();
    }
}
```

Usa números enteros en estas pruebas. `||` significa «o»: se repite si el número es demasiado pequeño **o** demasiado grande. Declara `equipo` antes de `do` para poder consultarlo en la condición y después del bucle. Observa el punto y coma que cierra el `do-while`.

1. Introduce 8, luego 0 y después 5. Debes ver tres peticiones y una sola confirmación.
2. Vuelve a ejecutar e introduce 1. ¿Cuántas veces se pregunta?
3. Amplía el intervalo hasta 12. Actualiza también el mensaje. Prueba 13 y después 12.

## Minutos 35–45 · Compara ambos bucles

En `CuentaAtras.java`, pon `segundos = 0` en la declaración inicial. Sustituye el bloque `while` completo por este fragmento. Conserva el mensaje final.

```java
do {
    System.out.println(segundos);
    segundos--;
} while (segundos > 0);
```

Predice la salida y ejecuta. Con el `while (segundos > 0)` original solo aparecía `Inicio`. Con esta versión aparecen `0` e `Inicio`. Explica a un compañero en qué momento se comprobó la condición en cada caso.

## Minutos 45–55 · Practica por tu cuenta

Abre el cuaderno de ejercicios. Resuelve el **1** y, si te queda tiempo, el **2**. Prueba cada programa con los datos indicados. Si te atascas, escribe en papel cuánto vale la variable justo antes y justo después de una vuelta.

## Minutos 55–60 · Comprueba lo aprendido

- Una impresora empieza con cero trabajos pendientes. ¿Qué bucle usarías para procesar la cola? Explica qué ocurrirá la primera vez que se compruebe la condición.
- Un menú debe mostrarse incluso si eliges salir en el primer intento. ¿Dónde colocarías la lectura de la opción?
- Si la cuenta atrás se repite indefinidamente, detén el programa con **Ctrl+C** en el terminal. Revisa si la variable se actualiza, si cambia en la dirección correcta y si has escrito por error un `;` justo después de la condición del `while` inicial. Ese punto y coma crearía un bloque de repetición vacío.
