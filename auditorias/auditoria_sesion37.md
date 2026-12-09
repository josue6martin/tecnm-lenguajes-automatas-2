
# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la función manualmente, tuve que cuidar que cada instrucción del ensamblador se escribiera en el orden correcto y en una línea separada. También tuve que revisar el tamaño del buffer para evitar que se copiara una cadena más grande de lo que podía almacenar. Se me complicó un poco manejar los porcentajes de los registros, porque en `printf` se debe escribir `%%` para que aparezca un solo `%` en el ensamblador. Además, fue importante validar los punteros para evitar errores cuando se reciben valores NULL.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Crear la función `emitir_funcion(const char *nombre, int retorno, char *salida, int cap)`. Debe generar ensamblador x86-64 comenzando con `.text`, seguido de `.globl nombre`, la etiqueta de la función, el prólogo `pushq %rbp` y `movq %rsp, %rbp`, cargar el valor de retorno en `%rax` y terminar con `leave` y `ret`. Cada instrucción debe estar en una línea terminada en salto de línea. Si algún puntero es NULL o el buffer no tiene espacio suficiente, debe devolver -1 sin escribir una salida incompleta. |
| **Output (O)** | Código C modular que respete la firma de la API, valide los parámetros, calcule el tamaño necesario del buffer y genere el ensamblador completo. Incluir análisis de complejidad. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en sistemas y compiladores.

Contexto:
Estoy trabajando en C99 con GCC y necesito implementar una función para integrar
la salida del backend de un compilador.

Rol:
Responde como un ingeniero de software que conoce C y ensamblador x86-64.

Especificación:
Implementa la función:
int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

La función debe generar un ensamblador completo que contenga:
.text
.globl <nombre>
<nombre>:
    pushq %rbp
    movq %rsp, %rbp
    movq $<retorno>, %rax
    leave
    ret

Cada instrucción debe terminar con un salto de línea.
Valida que nombre y salida no sean NULL y que cap sea mayor que cero.
Si el buffer no tiene espacio suficiente, devuelve -1 sin escribir una salida
incompleta. Utiliza snprintf para calcular el tamaño necesario y escribir de
forma segura en el buffer.

Output:
Devuelve únicamente el código C, incluyendo api_sesion37.h, sin agregar main().
El código debe compilar con -std=c11 -Wall -Wextra -Werror.
Explica brevemente la complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion37_c.c - Fase 2: El Cientifico
 *
 * Solución robusta generada por IA. Realiza un cálculo estricto y seguro
 * de los tamaños de buffer para evitar vulnerabilidades de desbordamiento.
 */
#include "api_sesion37.h"
#include <stdio.h>
#include <string.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    /* Validación de parámetros */
    if (!nombre || !salida || cap <= 0) {
        return -1;
    }

    /* Formato de la plantilla de ensamblador x86-64 */
    const char *formato =
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "    pushq %%rbp\n"
        "    movq %%rsp, %%rbp\n"
        "    movq $%d, %%rax\n"
        "    leave\n"
        "    ret\n";

    /* Primera pasada con snprintf enviando NULL para calcular de forma segura el tamaño exacto requerido */
    int requerido = snprintf(NULL, 0, formato, nombre, nombre, retorno);
    if (requerido < 0 || requerido >= cap) {
        return -1;
    }

    /* Segunda pasada: Escribir de forma segura en el buffer de salida definitivo */
    int escrito = snprintf(salida, cap, formato, nombre, nombre, retorno);
    if (escrito < 0 || escrito >= cap) {
        return -1;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %%rbp                 esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %%rax              esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* en los casos probados.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA no contempló directamente el caso de que el nombre de la función estuviera vacío o tuviera caracteres que pudieran generar una etiqueta de ensamblador inválida. Aunque las seis pruebas del harness pasaron, no se comprueban esos escenarios. También revisé que se validara la capacidad del buffer antes de escribir. La solución utiliza `snprintf` en dos pasadas: primero calcula el tamaño requerido y después escribe el resultado solamente si hay espacio suficiente. Como mejora, sería conveniente agregar pruebas para nombres vacíos, nombres inválidos y buffers con capacidad exacta.

---
**Firma digital:** josue6martin
