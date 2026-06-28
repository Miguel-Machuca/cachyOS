¡Excelente idea! Un cuestionario es una forma fantástica de reforzar el aprendizaje. Aquí tienes un cuestionario basado en la información oficial del **Manual de PHP** (php.net/manual/es), con preguntas que cubren desde conceptos básicos hasta temas más avanzados.

### 📝 Cuestionario de PHP - Nivel Principiante a Intermedio

**Instrucciones:** Lee cada pregunta y selecciona la respuesta que consideres correcta. Al final encontrarás las respuestas con explicaciones detalladas basadas en el manual oficial.

---

#### **Pregunta 1: Sintaxis Básica**
¿Cuál es la forma correcta de abrir un bloque de código PHP?
a) `<?php`
b) `<php>`
c) `<?>`
d) `<script language="php">`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: a) `<?php`**

**Explicación del Manual:**
- La etiqueta estándar y más común para iniciar un script PHP es `<?php`. Esta etiqueta garantiza la compatibilidad en todos los servidores y sistemas.
- La opción c) `<?>` (etiqueta corta) puede no estar habilitada en todas las configuraciones del servidor (`short_open_tag`).
- La opción d) era válida en versiones muy antiguas pero está obsoleta.
- **Fuente oficial:** [Manual PHP - Sintaxis Básica](https://www.php.net/manual/es/language.basic-syntax.phptags.php)
</details>

---

#### **Pregunta 2: Variables**
¿Cuál de estos nombres de variable es VÁLIDO en PHP?
a) `$2mi_variable`
b) `$mi-variable`
c) `$_variable1`
d) `$variable!`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: c) `$_variable1`**

**Explicación del Manual:**
- Un nombre de variable válido debe empezar con un signo de dólar (`$`), seguido de una letra o un guión bajo (`_`).
- Puede contener letras, números y guiones bajos, pero no puede empezar con un número.
- No puede contener espacios ni caracteres especiales como `-` o `!`.
- **Fuente oficial:** [Manual PHP - Variables](https://www.php.net/manual/es/language.variables.basics.php)
</details>

---

#### **Pregunta 3: Arrays**
¿Qué función se utiliza para agregar uno o más elementos al final de un array?
a) `array_push()`
b) `array_add()`
c) `array_insert()`
d) `array_append()`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: a) `array_push()`**

**Explicación del Manual:**
- `array_push()` trata al array como una pila (stack) y añade los valores pasados al final del array.
- La longitud del array aumenta según el número de elementos añadidos.
- **Fuente oficial:** [Manual PHP - array_push()](https://www.php.net/manual/es/function.array-push.php)
</details>

---

#### **Pregunta 4: Funciones**
¿Cuál es la salida del siguiente código?
```php
<?php
function sumar($a, $b) {
    return $a + $b;
}
echo sumar(5, "10 días");
?>
```
a) `15`
b) `10 días`
c) `Error`
d) `510 días`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: a) `15`**

**Explicación del Manual:**
- PHP es un lenguaje de tipado débil. Cuando se realiza una operación aritmética con un string que comienza con números, PHP intentará convertir ese string a un número.
- En este caso, "10 días" se convierte al número entero `10`.
- Por lo tanto, `5 + 10 = 15`.
- **Fuente oficial:** [Manual PHP - Conversión de tipos](https://www.php.net/manual/es/language.types.type-juggling.php)
</details>

---

#### **Pregunta 5: Estructuras de Control**
¿Cuál es la forma correcta de crear un bucle `for` que imprima los números del 1 al 3?
a)
```php
for ($i = 1; $i <= 3; $i++) {
    echo $i;
}
```
b)
```php
for ($i = 0; $i < 3; $i++) {
    echo $i;
}
```
c)
```php
for ($i = 1; $i < 3; $i++) {
    echo $i;
}
```

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: a)**

**Explicación del Manual:**
- La estructura `for` consta de tres expresiones: inicialización, condición y incremento.
- En la opción a): `$i = 1` (inicia en 1), `$i <= 3` (continúa mientras sea menor o igual a 3), `$i++` (incrementa de 1 en 1).
- Esto imprimirá: `123`.
- La opción b) imprimiría `012` y la c) imprimiría `12`.
- **Fuente oficial:** [Manual PHP - for](https://www.php.net/manual/es/control-structures.for.php)
</details>

---

#### **Pregunta 6: Programación Orientada a Objetos**
¿Cómo se define correctamente una clase en PHP?
a) `class MiClase { }`
b) `define class MiClase { }`
c) `function MiClase { }`
d) `new class MiClase { }`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: a) `class MiClase { }`**

**Explicación del Manual:**
- Una clase se define usando la palabra clave `class`, seguida del nombre de la clase y un par de llaves que encierran sus propiedades y métodos.
- No se necesita la palabra `new` para definir la clase (solo para crear instancias).
- **Fuente oficial:** [Manual PHP - Clases y Objetos](https://www.php.net/manual/es/language.oop5.basic.php)
</details>

---

#### **Pregunta 7: Manejo de Formularios**
¿Qué variable superglobal en PHP contiene los datos enviados mediante un formulario usando el método POST?
a) `$_GET`
b) `$_POST`
c) `$_REQUEST`
d) `$_SESSION`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: b) `$_POST`**

**Explicación del Manual:**
- `$_POST` es un array asociativo de variables pasadas al script actual a través del método POST de HTTP.
- `$_GET` se usa para datos enviados por método GET.
- `$_REQUEST` contiene tanto datos GET como POST, pero es menos seguro y específico.
- **Fuente oficial:** [Manual PHP - $_POST](https://www.php.net/manual/es/reserved.variables.post.php)
</details>

---

#### **Pregunta 8: Funciones de Strings**
¿Qué función devuelve la longitud de un string?
a) `strlen()`
b) `str_count()`
c) `count()`
d) `strlength()`

<details>
<summary>Ver respuesta correcta</summary>

**Respuesta correcta: a) `strlen()`**

**Explicación del Manual:**
- `strlen()` devuelve la longitud en bytes del string dado.
- `count()` se usa para contar elementos en un array.
- No existen `str_count()` ni `strlength()` como funciones nativas de PHP.
- **Fuente oficial:** [Manual PHP - strlen()](https://www.php.net/manual/es/function.strlen.php)
</details>

---

### 📊 Tu Resultado

Cuenta cuántas respuestas correctas tuviste:
- **7-8 correctas:** ¡Excelente! Tienes un muy buen entendimiento de los conceptos básicos de PHP.
- **5-6 correctas:** Buen progreso. Sigue practicando y consultando el manual.
- **0-4 correctas:** No te preocupes. PHP tiene una curva de aprendizaje. Sigue estudiando los conceptos básicos.

### 💡 Consejo Final

Te recomiendo visitar regularmente el **Manual Oficial de PHP** ([php.net/manual/es](https://www.php.net/manual/es)) cuando tengas dudas sobre alguna función o concepto. Es la fuente más confiable y siempre está actualizada.

¿Te gustaría que prepare más cuestionarios sobre temas específicos de PHP como bases de datos, seguridad o programación orientada a objetos?
