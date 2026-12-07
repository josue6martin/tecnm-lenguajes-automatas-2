
# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar el código manualmente, tuve que prestar atención a la diferencia entre las comparaciones con signo y sin signo, porque aunque utilizan los mismos operadores, las instrucciones de salto son diferentes. Por ejemplo, para el operador menor que (`<`) se utiliza `jl` cuando la comparación es con signo y `jb` cuando es sin signo. También tuve que cuidar el orden de las condiciones y utilizar `strcmp()` para comparar correctamente los operadores como cadenas de texto. Otro detalle fue contemplar qué hacer cuando llega un operador desconocido, para evitar devolver una instrucción incorrecta.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Traducir los operadores relacionales `<`, `<=`, `>`, `>=`, `==` y `!=` a instrucciones de salto condicional. Distinguir comparaciones con signo (`jl`, `jle`, `jg`, `jge`) y sin signo (`jb`, `jbe`, `ja`, `jae`). La igualdad y diferencia utilizan `je` y `jne`. También evaluar las comparaciones y devolver falso para operadores desconocidos. |
| **Output (O)** | Código modular en C que implemente `salto_para()` y `evaluar_salto()`, respetando las firmas establecidas y proporcionando un análisis de complejidad. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en sistemas y compiladores.

Necesito implementar en C las funciones salto_para() y evaluar_salto()
para la Sesión 36 de Lenguajes y Autómatas II.

Respeta exactamente estas firmas:
const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

Requisitos:
1. Los operadores válidos son <, <=, >, >=, == y !=.
2. Para comparaciones con signo utiliza:
   <  -> jl
   <= -> jle
   >  -> jg
   >= -> jge
3. Para comparaciones sin signo utiliza:
   <  -> jb
   <= -> jbe
   >  -> ja
   >= -> jae
4. Para igualdad utiliza je y para diferencia jne, sin importar el signo.
5. Si el operador es desconocido, salto_para() debe devolver "nop".
6. Si el operador es desconocido, evaluar_salto() debe devolver 0.
7. Valida que el puntero operador no sea NULL antes de utilizar strcmp().
8. No agregues una función main().
9. Incluye api_sesion36.h y respeta las firmas del contrato.
10. Utiliza código modular, claro y compatible con C.

Entrega el código completo y un análisis breve de su complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion36_c.c - Fase 2: El Cientifico
 *
 * Codigo optimizado generado mediante asistente IA de acuerdo al contrato C-R-E-O.
 */

#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (operador == NULL) return "nop";

    if (strcmp(operador, "==") == 0) return "je";
    if (strcmp(operador, "!=") == 0) return "jne";

    if (con_signo) {
        if (strcmp(operador, "<") == 0)  return "jl";
        if (strcmp(operador, "<=") == 0) return "jle";
        if (strcmp(operador, ">") == 0)  return "jg";
        if (strcmp(operador, ">=") == 0) return "jge";
    } else {
        if (strcmp(operador, "<") == 0)  return "jb";
        if (strcmp(operador, "<=") == 0) return "jbe";
        if (strcmp(operador, ">") == 0)  return "ja";
        if (strcmp(operador, ">=") == 0) return "jae";
    }

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (operador == NULL) return 0;

    if (strcmp(operador, "==") == 0) return (a == b);
    if (strcmp(operador, "!=") == 0) return (a != b);
    if (strcmp(operador, "<") == 0)  return (a < b);
    if (strcmp(operador, "<=") == 0) return (a <= b);
    if (strcmp(operador, ">") == 0)  return (a > b);
    if (strcmp(operador, ">=") == 0) return (a >= b);

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador.

**Entorno de compilación:** GCC 13.3.0 (Ubuntu 24.04.1). Compilación con `-std=c11 -Wall -Wextra -Werror`.

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* en los casos evaluados.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código, identifiqué que faltaba comprobar qué pasaba si se recibía un puntero `NULL` como operador. Si se utilizaba `strcmp()` directamente con ese valor, podía ocurrir un error durante la ejecución. La solución de IA sí contempla ese caso y devuelve `"nop"` en `salto_para()` y `0` en `evaluar_salto()`. También observé que el harness no prueba todos los operadores ni todas las combinaciones de signo, por lo que sería conveniente agregar pruebas para `<=`, `>`, `>=`, `!=` y operadores desconocidos. Los seis casos proporcionados se ejecutaron correctamente y no fue necesario modificar la implementación.

En cuanto a la complejidad, ambas funciones tienen un número fijo de comparaciones, por lo que su tiempo de ejecución es O(1) respecto a la cantidad de datos de entrada. El espacio adicional también es O(1), ya que no utilizan arreglos dinámicos ni memoria adicional.

---
**Firma digital:** `josue6martin`
