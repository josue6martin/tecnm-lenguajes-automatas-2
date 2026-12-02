
# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar esta práctica tuve que identificar cómo convertir el nombre de cada temporal en un desplazamiento dentro de la pila. La parte que más cuidado necesitó fue comprobar que el nombre comenzara con la letra `t` y que después tuviera solamente números, porque cualquier otro formato debía considerarse inválido. También tuve que respetar el tamaño de cada temporal, que es de 8 bytes, para calcular correctamente su posición. En la función de registros tuve que mantener el orden indicado de `%rax`, `%rbx`, `%r10` y `%r11`, y devolver `ninguno` cuando el índice no correspondiera a un registro disponible.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. La implementación debe respetar el contrato `api_sesion32.h` y compilar con `-Wall -Wextra -Werror`. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, compiladores y asignación de registros. |
| **Especificación (E)** | Implementar `slot_temporal()` para convertir nombres como `t0`, `t1` y `t7` en desplazamientos de pila mediante la fórmula `-8 * (N + 1)`. Los nombres inválidos deben devolver cero. Implementar `registro_de_trabajo()` para asignar los registros `%rax`, `%rbx`, `%r10` y `%r11` según el índice recibido, devolviendo `ninguno` si el índice está fuera del rango. |
| **Output (O)** | Código C modular que respete exactamente las firmas del contrato, sin incluir `main()`, con validación de entradas y análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Actúa como un ingeniero de software especializado en compiladores,
arquitectura de CPU y asignación de registros.

Contexto:
Estoy trabajando en la Sesión 32 de Lenguajes y Autómatas II.
Necesito implementar un asignador ingenuo de registros que convierta
nombres de temporales en desplazamientos de pila y asigne registros
de trabajo de acuerdo con un índice.

Rol:
Actúa como un programador experto en C, siguiendo buenas prácticas
de programación y respetando las restricciones de memoria.

Especificaciones:
1. Implementa exactamente estas funciones:
   int slot_temporal(const char *temporal);
   const char *registro_de_trabajo(int indice);

2. La función slot_temporal debe recibir nombres con el formato tN,
   donde N está compuesto únicamente por dígitos.

3. Cada temporal ocupa 8 bytes y su desplazamiento debe calcularse
   con la fórmula:
   -8 * (N + 1)

4. Si el nombre es NULL, no comienza con 't', no contiene dígitos
   después de la 't' o tiene caracteres adicionales, debe devolver 0.

5. La función registro_de_trabajo debe utilizar este orden:
   índice 0 -> %rax
   índice 1 -> %rbx
   índice 2 -> %r10
   índice 3 -> %r11

6. Si el índice es negativo o es mayor o igual a 4, debe devolver
   "ninguno".

7. Utiliza C estándar y evita accesos fuera de los límites de los
   arreglos.

8. No incluyas main(), porque el harness ya contiene su propia
   función principal.

9. El código debe compilar con GCC usando:
   -std=c11 -Wall -Wextra -Werror

Output:
Entrega el código C completo, respetando las firmas originales
de api_sesion32.h. Incluye comentarios breves y explica la
complejidad temporal y espacial de las funciones.
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion32_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion32.h. No puede traer main().
 */
#include "api_sesion32.h"
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

int slot_temporal(const char *temporal) {
    if (!temporal || temporal[0] != 't') {
        return 0;
    }

    // Validamos que despues de la 't' solo existan digitos numericos
    const char *ptr = temporal + 1;
    if (*ptr == '\0') {
        return 0; // Solo "t" es invalido
    }

    while (*ptr) {
        if (!isdigit((unsigned char)*ptr)) {
            return 0; // Caracter no numerico encontrado
        }
        ptr++;
    }

    // Conversion segura a entero
    int n = atoi(temporal + 1);
    return -8 * (n + 1);
}

const char *registro_de_trabajo(int indice) {
    static const char *registros[] = {
        "%rax", "%rbx", "%r10", "%r11"
    };
    int total_registros = sizeof(registros) / sizeof(registros[0]);

    if (indice >= 0 && indice < total_registros) {
        return registros[indice];
    }

    return "ninguno";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX.

**Entorno de compilación:** GCC 13.3.0 en Ubuntu 24.04.1. Se utilizó `-std=c11 -Wall -Wextra -Werror`.

### Salida del harness

**Resultado de la implementación manual:**

```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

**Resultado de la implementación de IA:**

```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

- [x] Caso base y límites superados sin *Crash*.
- [ ] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar el código de la IA encontré que utiliza `atoi()` para convertir el número que viene después de la letra `t`. Aunque primero comprueba que los caracteres sean dígitos, no valida si el número es demasiado grande para representarse como un entero. Por ejemplo, un temporal con una cantidad muy grande de dígitos podría provocar un resultado incorrecto por desbordamiento.
>
> También observé que el harness solamente comprueba algunos casos, como `t0`, `t7` y `x`, pero no prueba nombres como `t`, `t-1`, `t2a` o un temporal con un número demasiado grande. La IA sí valida que después de la letra `t` existan únicamente dígitos, pero le falta comprobar el rango antes de convertir el número.
>
> Como mejora, se debería sustituir `atoi()` por una conversión que permita detectar errores de rango, como `strtol()`, y comprobar que el resultado pueda utilizarse en la fórmula del desplazamiento sin provocar desbordamiento. Esta mejora queda como recomendación, ya que las pruebas registradas en el notebook no muestran que se haya implementado o comprobado.

---

**Firma digital:** josue6martin
