
# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar las funciones manualmente, tuve que cuidar que el cálculo de los bloques de arena redondeara correctamente hacia arriba, porque si quedaba espacio sobrante de un bloque, de todas formas se necesitaba reservarlo completo. También tuve que revisar cómo contar las reservas y liberaciones sin confundir los tokens de la bitácora. La parte que más atención necesitó fue detectar cuándo había una liberación sin una reserva previa y devolver -1, además de evitar aceptar caracteres o tokens inválidos. Para el cálculo del espacio utilicé `long long` para reducir el riesgo de desbordamiento al multiplicar la cantidad de objetos por su tamaño.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC sin bibliotecas externas, compilación con `-Wall -Wextra -Werror`. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, compiladores y administración de memoria. |
| **Especificación (E)** | Implementar `bloques_arena()` para calcular los bloques necesarios redondeando hacia arriba, y `fugas_en_log()` para contar las reservas que siguen activas. Si hay liberaciones de más o tokens inválidos, debe devolver -1. Respetar las firmas del archivo `api_sesion39.h`. |
| **Output (O)** | Código C modular, sin `main()`, compatible con el harness y con análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en C y desarrollo de compiladores.

Contexto:
Estoy trabajando en la Sesión 39 de Lenguajes y Autómatas II. Necesito implementar dos funciones en C11, utilizando GCC y sin bibliotecas externas. El código debe compilar con -Wall -Wextra -Werror.

Rol:
Responde como un ingeniero de software que prioriza la eficiencia, la seguridad de memoria y el cumplimiento exacto de las especificaciones.

Especificaciones:
1. Implementa int bloques_arena(int objetos, int tamano, int bloque);
   - Calcula el total de bytes multiplicando objetos por tamano.
   - Devuelve la cantidad de bloques necesarios, redondeando hacia arriba.
   - Si no hay objetos, devuelve 0.
   - Considera el uso de tipos adecuados para evitar desbordamientos.

2. Implementa int fugas_en_log(const char *log);
   - Recibe tokens separados por espacios.
   - El token "m" representa una reserva y aumenta el contador.
   - El token "f" representa una liberación y disminuye el contador.
   - Si hay más liberaciones que reservas o aparece un token inválido, devuelve -1.
   - Al terminar, devuelve la cantidad de reservas que siguen activas.
   - Maneja correctamente el puntero NULL.

Output:
Entrega únicamente código C modular, incluye api_sesion39.h, no agregues main() y respeta exactamente las firmas indicadas. Explica la complejidad temporal y espacial de cada función y considera los casos borde.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"
#include <string.h>
#include <stdlib.h>
#include <stdbool.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0 || tamano <= 0 || bloque <= 0) {
        return 0;
    }

    long long bytes_totales = (long long)objetos * (long long)tamano;
    long long numero_bloques = (bytes_totales + bloque - 1) / bloque;
    return (int)numero_bloques;
}

int fugas_en_log(const char *log) {
    if (log == NULL) {
        return -1;
    }

    int contador_reservas = 0;
    int i = 0;

    while (log[i] != '\0') {
        // Ignorar espacios en blanco iniciales o repetidos
        if (log[i] == ' ') {
            i++;
            continue;
        }

        // Leer el token actual
        char token_char = log[i];
        i++;

        // Validar que el token sea un solo carácter seguido de un espacio o fin de cadena
        if (log[i] != '\0' && log[i] != ' ') {
            return -1;
        }

        // Procesar la semántica de la operación
        if (token_char == 'm') {
            contador_reservas++;
        } else if (token_char == 'f') {
            contador_reservas--;
            if (contador_reservas < 0) {
                return -1;
            }
        } else {
            return -1;
        }
    }

    return contador_reservas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos y verificación del cálculo de bloques de arena y reservas de memoria pendientes.

### Salida del harness
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

*Compilación:* GCC 13.3.0 (Ubuntu 24.04.1), con las opciones `-std=c11 -Wall -Wextra -Werror`.

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni uso de memoria dinámica en las funciones evaluadas.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código de la IA, observé que en `bloques_arena()` no se validan los valores negativos de `objetos`, `tamano` o `bloque` de manera diferenciada; simplemente devuelve 0. Además, la operación para redondear hacia arriba suma `bloque - 1`, por lo que sería importante revisar posibles desbordamientos con valores muy grandes. En `fugas_en_log()` se validan los tokens de un solo carácter, pero el análisis se limita a los espacios normales y no contempla otros separadores. También faltaron pruebas para cadenas vacías, punteros NULL y tokens con varios caracteres. Como mejora, agregaría esas pruebas y validaciones para asegurar que las funciones respondan correctamente ante entradas inesperadas. El harness confirmó que los seis casos solicitados funcionan correctamente, aunque eso no significa que todos los casos posibles estén cubiertos.

---
**Firma digital:** josue6martin
