
# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar las funciones manualmente, tuve que prestar atención a cómo se representa el código de salida de un programa en Linux, ya que solamente se toman en cuenta los 8 bits menos significativos del valor que devuelve `main`. También tuve que recorrer la tabla de símbolos para contar únicamente los que terminan en `:U`, sin confundirlos con los que ya están definidos (`:T`). Una parte que tuve que cuidar fue no salirme de los límites de la cadena al revisar los caracteres siguientes y considerar correctamente cuando la tabla está vacía.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Implementar `codigo_salida(int retorno_main)` para recortar el valor a 8 bits y `simbolos_sin_resolver(const char *tabla)` para contar los tokens separados por espacios que terminan exactamente en `:U`. Una tabla NULL o vacía debe devolver 0. Los símbolos terminados en `:T` o cualquier otro texto no deben contarse. |
| **Output (O)** | Código C modular que respete las firmas de `api_sesion38.h`, sin incluir `main()`, y que compile con `-Wall -Wextra -Werror`. Incluir análisis de complejidad. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en sistemas y compiladores.

Contexto:
Estoy trabajando en C con GCC y necesito implementar dos funciones relacionadas
con el enlace de programas y la creación de binarios ejecutables ELF.

Rol:
Responde como un ingeniero de software con conocimientos de C y del funcionamiento
del enlazador en Linux.

Especificación:
Implementa las siguientes funciones respetando exactamente sus firmas:

int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

La función codigo_salida debe devolver el valor de retorno de main recortado a
sus 8 bits menos significativos, utilizando la operación retorno_main & 0xFF.

La función simbolos_sin_resolver debe recorrer una cadena que contiene símbolos
separados por espacios y contar únicamente los tokens que terminan exactamente
en :U. Los tokens terminados en :T no deben contarse.
Si tabla es NULL o está vacía, debe devolver 0.
No debe modificar la cadena original ni acceder fuera de sus límites.

Output:
Devuelve únicamente el código C, incluye api_sesion38.h y no agregues main().
El código debe compilar con -std=c11 -Wall -Wextra -Werror.
Incluye una breve explicación de la complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion38_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion38.h. No puede traer main().
 */
#include "api_sesion38.h"
#include <string.h>

/**
 * @brief Recorta un codigo de retorno de main al byte de menor peso (8 bits).
 * En sistemas POSIX/Linux, el codigo de salida real de un proceso se limita a
 * los bits 0-7 del valor retornado.
 */
int codigo_salida(int retorno_main) {
    return (unsigned char)retorno_main;
}

/**
 * @brief Cuenta los simbolos indefinidos (:U) dentro de una tabla de simbolos.
 * Se utiliza una estrategia de segmentacion segura duplicando la cadena constante
 * en la pila mediante un arreglo local para evitar modificar el parametro original.
 */
int simbolos_sin_resolver(const char *tabla) {
    if (tabla == NULL || *tabla == '\0') {
        return 0;
    }

    int contador = 0;
    char copia[1024];

    // Copia segura de la tabla de simbolos para tokenizacion
    strncpy(copia, tabla, sizeof(copia) - 1);
    copia[sizeof(copia) - 1] = '\0';

    char *token = strtok(copia, " ");
    while (token != NULL) {
        size_t len = strlen(token);
        // Validamos si el token termina exactamente en ":U"
        if (len >= 2 && strcmp(token + len - 2, ":U") == 0) {
            contador++;
        }
        token = strtok(NULL, " ");
    }

    return contador;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* en los casos probados.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA utilizó un arreglo local de 1024 caracteres para copiar la tabla antes de separarla con `strtok`. El problema es que si la tabla original supera ese tamaño, se puede truncar y dejar símbolos sin contar. También `strtok` modifica la copia y utiliza estado interno, por lo que sería mejor recorrer la cadena original directamente. Para mejorar la solución, se podrían agregar pruebas con tablas más largas, varios espacios entre símbolos y un puntero NULL. El harness comprueba la cadena vacía, pero no evalúa todos esos casos. La complejidad de `codigo_salida` es O(1), mientras que `simbolos_sin_resolver` recorre la cadena y tiene complejidad O(n).

---
**Firma digital:** josue6martin
