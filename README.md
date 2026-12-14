# Ejercicios de Bucles en Java

Proyecto de consola de **nivel inicial** para practicar la repetición de instrucciones en Java usando los bucles `for` y `while`.

## Estructura del proyecto

```text
loop-java/
├── .gitignore
├── README.md
└── src/
    └── ejercicios/
        └── EjerciciosBucles.java
```

El código que debes completar está en [EjerciciosBucles.java](src/ejercicios/EjerciciosBucles.java), dentro de los métodos `exercise1()` y `exercise2()` (busca los comentarios `// TODO`). Recuerda escribir los nombres de variables y métodos en inglés.

## Cómo compilar y ejecutar

Necesitas un **JDK 8 o posterior** con `javac` y `java` disponibles.

Desde la carpeta `loop-java`, crea la carpeta de salida la primera vez (`mkdir out`) y luego compila y ejecuta:

```shell
javac -encoding UTF-8 -d out -sourcepath src src/ejercicios/EjerciciosBucles.java
java -cp out ejercicios.EjerciciosBucles
```

> Si usas IntelliJ IDEA o VS Code, abre esta carpeta, marca `src` como carpeta de código fuente (*Sources Root*) si el editor lo pide y pulsa **Run** en `EjerciciosBucles.main`.

## Ejercicios

### Ejercicio 1: Tabla de multiplicar (bucle `for`)

**Qué practicas:** usar un bucle `for` cuando conoces de antemano cuántas repeticiones necesitas.

**Pasos:**
A partir de `int number = 5;` ya declarado en el archivo:
1. Escribe un bucle `for` (con `multiplier`) que vaya desde `1` hasta `10` (ambos incluidos).
2. En cada vuelta, calcula `result = number * multiplier` y muestra la operación con el formato `5 x 1 = 5`.

**Salida esperada:**

```text
=== Ejercicio 1: Tabla de multiplicar ===
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### Ejercicio 2: Cuenta atrás para el despegue (bucle `while`)

**Qué practicas:** usar un bucle `while` con una condición de parada y actualizar la variable de control en cada vuelta.

**Pasos:**
A partir de `int counter = 5;` ya declarado en el archivo:
1. Crea un bucle `while` que se ejecute mientras `counter > 0`.
2. Dentro del bucle, imprime el valor de `counter` y réstale `1` (`counter--`).
3. Cuando termine el bucle, imprime `"¡Despegue!"`.

**Salida esperada:**

```text
=== Ejercicio 2: Cuenta atrás ===
5
4
3
2
1
¡Despegue!
```

## Pistas y errores frecuentes

- **Quedarse una vuelta corto en `for`:** si escribes `multiplier < 10`, el bucle terminará en `9`. Para incluir el `10`, usa `multiplier <= 10`.
- **Bucle infinito en `while`:** recuerda modificar `counter` dentro del `while` (`counter--`). Si no cambia su valor, la condición `counter > 0` nunca dejará de cumplirse y el programa no terminará.
- **Dónde poner `"¡Despegue!"`:** debe ir **fuera** del bucle `while` (después de su llave de cierre `}`) para que solo se imprima una vez al final.
