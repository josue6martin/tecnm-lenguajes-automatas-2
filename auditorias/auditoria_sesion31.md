
# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar el ejercicio manualmente, tuve que cuidar que las operaciones del cuádruplo se interpretaran correctamente y que cada operador tuviera su mnemónico correspondiente en ensamblador x86-64. También tuve que prestar atención al uso de `sscanf`, porque necesitaba leer la variable temporal, los dos números y el operador sin confundir el orden de los datos. Otra dificultad fue manejar correctamente los cuádruplos mal formados, ya que si no se obtenían los cuatro elementos esperados, la función debía devolver cero. Para evitar problemas de memoria utilicé un arreglo de tamaño fijo para guardar la variable temporal.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. Implementación en C compatible con el contrato `api_sesion31.h` y compilación con `-Wall -Wextra -Werror`. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, arquitectura de CPU y compiladores. |
| **Especificación (E)** | Implementar `mnemonico(char op)` para traducir los operadores `+`, `-` y `*` a `addq`, `subq` e `imulq`. Implementar `ejecutar_tac(const char *tac)` para interpretar cuádruplos con literales decimales con signo y ejecutar la operación correspondiente. Los operadores desconocidos deben devolver `nop` y los cuádruplos mal formados deben devolver cero. |
| **Output (O)** | Código C modular que respete exactamente las firmas del contrato, sin incluir `main()`, acompañado de un análisis de complejidad y preparado para superar el harness. |

### 2.2 Prompt Estructurado

```text
Actúa como un ingeniero de software especializado en compiladores y arquitectura x86-64.

Contexto:
Estoy trabajando en la Sesión 31 de Lenguajes y Autómatas II. Necesito implementar dos funciones en C para traducir operadores de TAC a mnemónicos de ensamblador y ejecutar operaciones aritméticas representadas mediante cuádruplos.

Rol:
Actúa como un programador experto en C y arquitectura de CPU, respetando buenas prácticas de programación y manejo de memoria.

Especificaciones:
1. Implementa exactamente estas funciones:
   const char *mnemonico(char op);
   long ejecutar_tac(const char *tac);

2. La función mnemonico debe devolver:
   '+' -> "addq"
   '-' -> "subq"
   '*' -> "imulq"
   Cualquier otro operador -> "nop"

3. La función ejecutar_tac debe recibir cuádruplos con el formato:
   tN = A op B

4. Los operandos A y B son números decimales con signo.
5. Debe ejecutar correctamente suma, resta y multiplicación.
6. Si el cuádruplo está mal formado o el puntero tac es NULL, debe devolver 0.
7. Utiliza sscanf de forma segura, evitando desbordamientos en los arreglos.
8. No incluyas main(), porque el harness ya contiene su propia función principal.
9. El código debe compilar con GCC usando:
   -std=c11 -Wall -Wextra -Werror

Output:
Entrega únicamente el código C completo, respetando las firmas originales de api_sesion31.h. Incluye comentarios breves y explica la complejidad temporal y espacial de las funciones.
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion31_c.c - Fase 2: El Cientifico
 *
 * Solución óptima y robusta generada bajo el contrato C-R-E-O.
 */
#include "api_sesion31.h"
#include <stdio.h>
#include <string.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    if (!tac) return 0;

    char temp_var[32];
    long op1 = 0;
    long op2 = 0;
    char op = '\0';

    // Intenta parsear el formato: t[num] = [num] [op] [num]
    int parsed = sscanf(tac, "%31s = %ld %c %ld", temp_var, &op1, &op, &op2);
    if (parsed != 4) {
        return 0; // Estructura del cuadruplo mal formada
    }

    switch (op) {
        case '+': return op1 + op2;
        case '-': return op1 - op2;
        case '*': return op1 * op2;
        default:  return 0;
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU.

**Entorno de compilación:** GCC 13.3.0 en Ubuntu 24.04.1. Se utilizó `-std=c11 -Wall -Wextra -Werror`.

### Salida del harness

**Resultado de la implementación manual:**

```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

**Resultado de la implementación de IA:**

```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

- [x] Caso base y límites superados sin *Crash*.
- [ ] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Aunque la implementación de IA pasó las seis pruebas del harness, al revisar el código encontré que no se comprueban todos los posibles casos de entrada. Por ejemplo, si el texto contiene una operación con números demasiado grandes para el tipo `long`, `sscanf` puede fallar al convertirlos. Tampoco se verifica que el operador leído sea uno de los tres permitidos antes de devolver el resultado, aunque en ese caso la función sí devuelve cero.
>
> Otro detalle es que el arreglo `temp_var` tiene un tamaño limitado de 32 caracteres y el formato `%31s` evita que se escriba fuera de sus límites. Sin embargo, no se comprueba que el nombre de la variable tenga realmente el formato `tN`. El harness solamente prueba operaciones sencillas con nombres como `t0`, `t1` y `t2`, por lo que estos casos adicionales no quedaron comprobados.
>
> Como mejora, se podría validar el formato completo del cuádruplo, comprobar los límites de los números y verificar que el nombre de la variable temporal cumpla con el formato esperado. No afirmo que estas mejoras hayan sido probadas; las identifico como aspectos pendientes después de revisar el código.

---

**Firma digital:** josue6martin
