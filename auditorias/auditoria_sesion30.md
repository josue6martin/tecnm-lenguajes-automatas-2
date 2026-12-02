
# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353                
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar la implementación manual, me costó organizar el recorrido del árbol para procesar primero las operaciones que están más abajo y después generar el resultado de las operaciones principales. También tuve que cuidar que las operaciones con valores constantes se calcularan directamente, sin generar instrucciones innecesarias. Otro detalle fue controlar los temporales para que se generaran en orden, como `_t0`, `_t1`, etc. Además, tuve que considerar el tamaño de los arreglos y los límites de los buffers para no escribir fuera de la memoria disponible. En mi primera implementación también me enfoqué en la suma con cero, pero todavía faltaban algunas identidades algebraicas que sí eran necesarias para optimizar mejor el TAC.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC, utilizando la estructura `Nodo` declarada en `api_sesion30.h`, sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, compiladores y generación de código intermedio. |
| **Especificación (E)** | Implementar `generar_tac_opt()` respetando exactamente su firma. Recorrer el AST de forma recursiva, generar TAC, plegar subárboles constantes, aplicar las identidades `x + 0`, `x * 1` y `x * 0`, y evitar plegar divisiones entre cero. También se debe devolver el literal o temporal donde queda el resultado, respetando los límites de los buffers. |
| **Output (O)** | Código C modular, sin `main()`, compatible con `-Wall -Wextra -Werror`, acompañado de un análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 30 de Lenguajes y Autómatas II.
Necesito implementar un generador de código de tres direcciones
(TAC) que traduzca un árbol de sintaxis abstracta (AST) a
instrucciones optimizadas.

Rol:
Actúa como un ingeniero de software especializado en compiladores,
generación de código intermedio y programación en C.

Especificación:
Implementa la función:

int generar_tac_opt(const Nodo *raiz, char lineas[][64],
                    int max, char *resultado, int cap);

Debes respetar la estructura Nodo definida en api_sesion30.h.

Requisitos:
1. Recorrer el AST de forma recursiva.
2. Procesar primero los nodos hijos y después el operador principal.
3. Plegar subárboles que contengan únicamente valores numéricos.
4. No generar instrucciones para operaciones que puedan
   resolverse durante la compilación.
5. Aplicar las identidades algebraicas:
   - x + 0 = x
   - x * 1 = x
   - x * 0 = 0
6. No plegar divisiones entre cero; generar la instrucción
   correspondiente para que llegue al backend.
7. Generar temporales consecutivos con el formato _t0, _t1, etc.
8. Guardar cada instrucción en lineas, sin superar max.
9. Guardar en resultado el literal o temporal que contiene
   el resultado final.
10. Respetar los tamaños de los buffers y evitar accesos
    fuera de sus límites.
11. No utilizar memoria dinámica ni variables globales
    innecesarias.
12. No incluir main() porque el harness proporciona esa función.

Output:
Devuelve únicamente el código C completo, modular y compilable.
Debe respetar exactamente la firma solicitada y funcionar con:

gcc -std=c11 -Wall -Wextra -Werror

Incluye también un análisis breve de la complejidad temporal
y espacial de la implementación.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

static int t_idx = 0;

static int es_numero(const char *s) {
    if (!s || *s == '\0') return 0;
    if (*s == '-' || *s == '+') s++;
    if (*s == '\0') return 0;
    while (*s) {
        if (!isdigit((unsigned char)*s)) return 0;
        s++;
    }
    return 1;
}

static int generar_tac_recursivo(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap, int *num_lineas) {
    if (!raiz) return 0;

    if (raiz->tipo == 'N' || raiz->tipo == 'V') {
        snprintf(resultado, cap, "%.15s", raiz->valor);
        return 1;
    }

    char res_izq[16] = {0};
    char res_der[16] = {0};

    generar_tac_recursivo(raiz->izq, lineas, max, res_izq, sizeof(res_izq), num_lineas);
    generar_tac_recursivo(raiz->der, lineas, max, res_der, sizeof(res_der), num_lineas);

    if (es_numero(res_izq) && es_numero(res_der)) {
        long v_izq = strtol(res_izq, NULL, 10);
        long v_der = strtol(res_der, NULL, 10);
        long calc = 0;
        int divisible = 1;

        if (raiz->op == '+') calc = v_izq + v_der;
        else if (raiz->op == '-') calc = v_izq - v_der;
        else if (raiz->op == '*') calc = v_izq * v_der;
        else if (raiz->op == '/') {
            if (v_der != 0) {
                calc = v_izq / v_der;
            } else {
                divisible = 0;
            }
        }

        if (divisible) {
            snprintf(resultado, cap, "%ld", calc);
            return 1;
        }
    }

    if (raiz->op == '+') {
        if (strcmp(res_der, "0") == 0) {
            snprintf(resultado, cap, "%.15s", res_izq);
            return 0;
        }
        if (strcmp(res_izq, "0") == 0) {
            snprintf(resultado, cap, "%.15s", res_der);
            return 0;
        }
    }

    if (raiz->op == '*') {
        if (strcmp(res_der, "1") == 0) {
            snprintf(resultado, cap, "%.15s", res_izq);
            return 0;
        }
        if (strcmp(res_izq, "1") == 0) {
            snprintf(resultado, cap, "%.15s", res_der);
            return 0;
        }
        if (strcmp(res_der, "0") == 0) {
            snprintf(resultado, cap, "0");
            return 1;
        }
        if (strcmp(res_izq, "0") == 0) {
            snprintf(resultado, cap, "0");
            return 1;
        }
    }

    char temporal[16];
    snprintf(temporal, sizeof(temporal), "_t%d", t_idx++);

    if (*num_lineas < max) {
        snprintf(lineas[*num_lineas], 64,
                 "%.15s = %.15s %c %.15s",
                 temporal, res_izq, raiz->op, res_der);
        (*num_lineas)++;
    }

    snprintf(resultado, cap, "%s", temporal);
    return 0;
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap) {
    t_idx = 0;
    int num_lineas = 0;

    generar_tac_recursivo(raiz, lineas, max, resultado, cap, &num_lineas);

    return num_lineas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Suite de 6 casos de prueba con expresiones y árboles AST.

### Salida del harness

**Ejecución de la implementación manual (`artesano_sesion30_c.c`):**

```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

**Ejecución de la implementación de IA (`ia_sesion30_c.c`):**

```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

- [x] Los seis casos del harness superaron las pruebas sin presentar un crash.
- [ ] No existen accesos fuera de límites ni problemas de memoria en todos los casos posibles. Los seis casos probados no demuestran por sí solos que esto se cumpla para cualquier entrada.
- [x] La complejidad teórica coincide con el recorrido recursivo implementado para los casos evaluados.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Aunque la implementación de la IA pasó las seis pruebas, al revisar el código encontré que no valida correctamente los punteros ni los tamaños de los buffers antes de utilizarlos. Por ejemplo, si `resultado` es NULL o si `cap` no es válido, la función puede intentar escribir en una dirección incorrecta. También puede existir un problema si se recibe un árbol muy profundo, porque el recorrido es recursivo y podría consumir demasiada pila. Otro detalle es que no se comprueba si las operaciones aritméticas con `long` producen un desbordamiento.
>
> La IA sí contempla la división entre cero, ya que evita calcularla y deja que se genere la instrucción TAC. También implementa las identidades de suma y multiplicación solicitadas. Para la revisión crítica identifiqué que hacen falta validaciones de los argumentos, control de los tamaños y comprobaciones de desbordamiento. Estos casos adicionales no fueron ejecutados en el harness proporcionado, por lo que no afirmo que ya estén corregidos. Las seis pruebas originales sí fueron superadas tanto por mi implementación manual como por la de la IA.

---

**Firma digital:** josue6martin
