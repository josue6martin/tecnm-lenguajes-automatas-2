
# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353               
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la función tuve que cuidar que solamente se hicieran los cálculos cuando los dos operandos fueran números enteros completos. También tuve que revisar que no se intentara dividir entre cero, porque eso podría provocar un error. Otra parte que me costó fue aplicar correctamente las identidades algebraicas, como cuando se suma cero o se multiplica por uno, sin modificar el resultado de la operación. Para escribir la salida utilicé `snprintf`, tomando en cuenta la capacidad del búfer para evitar escribir fuera de sus límites.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. Para esta práctica se utilizó C con GCC. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Implementar la función `plegar()` para realizar plegado de constantes e identidades algebraicas en instrucciones TAC. Debe validar que los operandos sean enteros completos, calcular operaciones compatibles, simplificar identidades y conservar la instrucción original cuando no sea posible optimizarla. También debe evitar la división entre cero y respetar la capacidad del búfer. |
| **Output (O)** | Código modular en C que respete la firma de `api_sesion28.h`, sin función `main()`, acompañado de un análisis de complejidad y listo para compilar con `-Wall -Wextra -Werror`. |

### 2.2 Prompt Estructurado
```text
Contexto:
Estoy trabajando en la Sesión 28 de Lenguajes y Autómatas II.
Necesito implementar una función de optimización local llamada
plegar(), que aplique Constant Folding e identidades algebraicas
sobre instrucciones de código de tres direcciones (TAC).

Rol:
Actúa como un ingeniero de software especializado en compiladores
y programación en C.

Especificación:
Implementa exactamente la siguiente función:

void plegar(char *dst, int cap, const char *res,
            const char *op, const char *a, const char *b);

La función debe cumplir estos requisitos:

1. Detectar si los dos operandos son números enteros completos.
   No debe aceptar prefijos numéricos ni texto sobrante.

2. Si ambos operandos son enteros, debe realizar el cálculo
   correspondiente para los operadores +, - y *.

3. Si se intenta dividir entre cero, debe conservar la
   instrucción original sin provocar una excepción.

4. Aplicar las siguientes identidades algebraicas:
   x + 0 = x
   0 + x = x
   x * 1 = x
   1 * x = x
   x * 0 = 0
   0 * x = 0

5. Si no se puede realizar el plegado ni aplicar una identidad,
   debe conservar la operación original en formato TAC.

6. Utilizar snprintf para escribir en dst respetando el límite cap.

7. Validar los argumentos necesarios para evitar accesos
   inválidos y no utilizar memoria dinámica.

8. No incluir main(), variables globales ni cambiar la firma
   de la función.

Output:
Devuelve el código completo en C, modular y compatible con GCC.
Debe compilar con -std=c11 -Wall -Wextra -Werror.
Incluye una explicación breve de la complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion28_c.c - Fase 2: El Cientifico
 *
 * Solución optimizada y robusta generada por la IA que implementa
 * de manera estricta el contrato de plegado de constantes e identidades.
 */
#include "api_sesion28.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <stdbool.h>

/* Función auxiliar para validar si una cadena contiene un entero completo válido */
static bool es_entero_valido(const char *str) {
    if (str == NULL || *str == '\0') {
        return false;
    }
    int i = 0;
    if (str[i] == '-' || str[i] == '+') {
        i++;
    }
    if (str[i] == '\0') {
        return false;
    }
    while (str[i] != '\0') {
        if (!isdigit((unsigned char)str[i])) {
            return false;
        }
        i++;
    }
    return true;
}

void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b) {
    if (dst == NULL || cap <= 0) return;

    bool a_es_num = es_entero_valido(a);
    bool b_es_num = es_entero_valido(b);

    // --- 1. Plegado de constantes (Ambos operandos son enteros) ---
    if (a_es_num && b_es_num) {
        long long val_a = strtoll(a, NULL, 10);
        long long val_b = strtoll(b, NULL, 10);
        long long resultado = 0;
        bool operacion_valida = false;

        if (strcmp(op, "+") == 0) {
            resultado = val_a + val_b;
            operacion_valida = true;
        } else if (strcmp(op, "-") == 0) {
            resultado = val_a - val_b;
            operacion_valida = true;
        } else if (strcmp(op, "*") == 0) {
            resultado = val_a * val_b;
            operacion_valida = true;
        } else if (strcmp(op, "/") == 0) {
            if (val_b != 0) {
                resultado = val_a / val_b;
                operacion_valida = true;
            }
        } else if (strcmp(op, "%") == 0) {
            if (val_b != 0) {
                resultado = val_a % val_b;
                operacion_valida = true;
            }
        }

        if (operacion_valida) {
            snprintf(dst, cap, "%s = %lld", res, resultado);
            return;
        }
    }

    // --- 2. Identidades algebraicas ---
    // Identidad de la suma: x + 0 -> x  o  0 + x -> x
    if (strcmp(op, "+") == 0) {
        if (b_es_num && strtoll(b, NULL, 10) == 0) {
            snprintf(dst, cap, "%s = %s", res, a);
            return;
        }
        if (a_es_num && strtoll(a, NULL, 10) == 0) {
            snprintf(dst, cap, "%s = %s", res, b);
            return;
        }
    }

    // Identidad de la resta: x - 0 -> x
    if (strcmp(op, "-") == 0) {
        if (b_es_num && strtoll(b, NULL, 10) == 0) {
            snprintf(dst, cap, "%s = %s", res, a);
            return;
        }
    }

    // Identidades de la multiplicación: x * 1 -> x, x * 0 -> 0
    if (strcmp(op, "*") == 0) {
        if (b_es_num) {
            long long val_b = strtoll(b, NULL, 10);
            if (val_b == 1) {
                snprintf(dst, cap, "%s = %s", res, a);
                return;
            } else if (val_b == 0) {
                snprintf(dst, cap, "%s = 0", res);
                return;
            }
        }
        if (a_es_num) {
            long long val_a = strtoll(a, NULL, 10);
            if (val_a == 1) {
                snprintf(dst, cap, "%s = %s", res, b);
                return;
            } else if (val_a == 0) {
                snprintf(dst, cap, "%s = 0", res);
                return;
            }
        }
    }

    // Identidades de la división: x / 1 -> x, 0 / x -> 0 (si x != 0)
    if (strcmp(op, "/") == 0) {
        if (b_es_num && strtoll(b, NULL, 10) == 1) {
            snprintf(dst, cap, "%s = %s", res, a);
            return;
        }
        if (a_es_num && strtoll(a, NULL, 10) == 0) {
            // Solo si b no es 0 literal para evitar indeterminaciones
            if (!(b_es_num && strtoll(b, NULL, 10) == 0)) {
                snprintf(dst, cap, "%s = 0", res);
                return;
            }
        }
    }

    // --- 3. En cualquier otro caso, mantener la instrucción TAC original ---
    snprintf(dst, cap, "%s = %s %s %s", res, a, op, b);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes.

### Salida del harness
```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

* [x] Los seis casos del harness se ejecutaron sin provocar un Crash.
* [ ] Se comprobaron todos los límites de memoria y no existen accesos fuera de límites ni Memory Leaks.
* [x] La complejidad teórica coincide con la implementación para las operaciones evaluadas.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código de la IA encontré que no contempla correctamente los números que están fuera del rango de un `long long`. Aunque valida que la cadena tenga solamente dígitos, después utiliza `strtoll()` sin comprobar si el número se puede representar. También las operaciones de suma, resta y multiplicación podrían provocar un desbordamiento de entero si el resultado supera el límite permitido.
>
> Para atender este problema, identifiqué que se necesita comprobar el rango de los operandos y validar que el resultado de cada operación sea representable antes de realizar el plegado. También sería necesario comprobar los punteros de entrada, como `op` y `res`, antes de utilizarlos. Estos casos adicionales no forman parte de las seis pruebas ejecutadas, por lo que los dejo señalados como mejoras pendientes y no como correcciones ya comprobadas. El harness confirmó que los seis casos solicitados funcionan tanto con mi implementación manual como con la de la IA.

---
**Firma digital:** josue6martin
