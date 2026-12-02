
# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353                      
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la función me costó un poco controlar cuándo debía eliminar las instrucciones y cuándo tenía que volver a conservarlas. Tuve que utilizar una variable que indicara si el código estaba muerto o vivo. También tuve que cuidar que las instrucciones GOTO y RETURN no se eliminaran, porque solamente se debe descartar lo que aparece después de ellas hasta encontrar una etiqueta. Para compactar las instrucciones utilicé un arreglo auxiliar y después copié los resultados al arreglo original. También tuve que considerar que, si la lista está vacía, la función debe devolver 0.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC, utilizando la interfaz definida en `api_sesion29.h` y compilando con `-Wall -Wextra -Werror`. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, compiladores y optimización de código intermedio. |
| **Especificación (E)** | Implementar `eliminar_muerto(char lineas[][64], int n)`. Debe detectar instrucciones GOTO y RETURN, conservarlas, eliminar las instrucciones posteriores hasta encontrar una etiqueta que termina en dos puntos, conservar las etiquetas y compactar el arreglo sin cambiar el orden de las instrucciones que sobreviven. Si la lista está vacía o el tamaño es menor o igual a cero, debe devolver 0. No debe utilizar `main()`. |
| **Output (O)** | Código modular en C que respete exactamente la firma de la función, trabaje sobre el mismo arreglo y devuelva la nueva cantidad de instrucciones. Incluir un análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado
```text
Contexto:
Estoy trabajando en la Sesión 29 de Lenguajes y Autómatas II.
Necesito implementar una función en C para realizar la eliminación
de código muerto (Dead Code Elimination) en una lista de instrucciones TAC.

Rol:
Actúa como un ingeniero de software especializado en compiladores
y optimización de código intermedio.

Especificación:
Implementa la función:
int eliminar_muerto(char lineas[][64], int n);

La función debe cumplir con lo siguiente:
1. Recibir un arreglo de instrucciones TAC, donde cada instrucción
   ocupa un espacio de 64 caracteres.
2. Detectar las instrucciones GOTO y RETURN.
3. Conservar la instrucción GOTO o RETURN que se encuentre.
4. Eliminar todas las instrucciones posteriores a un GOTO o RETURN
   hasta encontrar una etiqueta.
5. Una etiqueta se identifica porque termina con dos puntos (:).
6. Las etiquetas siempre deben conservarse porque representan
   puntos a los que puede llegar el flujo del programa.
7. Al encontrar una etiqueta, el código vuelve a considerarse vivo.
8. Compactar las instrucciones que sobreviven en el mismo arreglo,
   respetando su orden original.
9. Devolver la nueva cantidad de instrucciones.
10. Si n es menor o igual a cero, devolver 0.
11. Respetar la firma exacta de la función.
12. No utilizar main(), memoria dinámica ni bibliotecas no estándar.

Output:
Entrega únicamente el código modular en C, compatible con C11,
que compile con -Wall -Wextra -Werror. Incluye un análisis
de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion29_c.c - Fase 2: El Cientifico
 *
 * Solución de optimización de código inalcanzable (Dead Code Elimination).
 */
#include "api_sesion29.h"
#include <string.h>
#include <stdbool.h>

int eliminar_muerto(char lineas[][64], int n) {
    if (n <= 0) {
        return 0;
    }

    int write_idx = 0;
    bool is_dead_zone = false;

    for (int i = 0; i < n; i++) {
        size_t len = strlen(lineas[i]);
        bool is_label = (len > 0 && lineas[i][len - 1] == ':');

        if (is_label) {
            is_dead_zone = false;
        }

        if (!is_dead_zone) {
            if (write_idx != i) {
                strcpy(lineas[write_idx], lineas[i]);
            }
            write_idx++;
        }

        if (strstr(lineas[i], "GOTO") != NULL || strstr(lineas[i], "RETURN") != NULL) {
            is_dead_zone = true;
        }
    }

    return write_idx;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables.

### Salida del harness
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No se observaron accesos fuera de límites ni *Memory Leaks* en las pruebas ejecutadas.
* [x] La complejidad teórica coincide con la implementada para los casos probados.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código de la IA encontré que utiliza `strstr()` para detectar las palabras GOTO y RETURN. Esto puede ocasionar que una instrucción que contenga esas palabras como parte de otro texto también sea considerada como un salto o retorno. Por ejemplo, una línea que tenga la palabra GOTO dentro de un identificador podría activar incorrectamente la eliminación de código. También observé que la función utiliza `strlen()` y supone que cada línea recibida termina correctamente con `\0`. Los seis casos del harness pasaron, pero no se probaron esos escenarios. Como mejora, se podría hacer una detección más precisa de las instrucciones GOTO y RETURN, en lugar de buscar solamente esas palabras dentro de cualquier parte de la línea. Esta mejora queda como una recomendación, ya que no fue implementada ni probada en esta sesión.

---
**Firma digital:** josue6martin
