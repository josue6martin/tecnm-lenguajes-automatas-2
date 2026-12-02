
# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar las funciones manualmente, tuve que identificar cómo calcular las ranuras que se necesitan cuando las variables vivas superan la cantidad de registros disponibles. También tuve que tener cuidado al recorrer el arreglo de próximos usos para encontrar cuál variable debía salir de los registros. El detalle más importante fue que, si dos variables tienen el mismo próximo uso, se debe conservar el índice menor como víctima. Para resolverlo utilicé un ciclo `for` y solamente actualicé el índice cuando encontraba un valor estrictamente mayor. Además, agregué una condición para evitar recorrer un arreglo cuando es NULL o no tiene elementos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC, utilizando las funciones declaradas en `api_sesion33.h`, con compilación mediante `-Wall -Wextra -Werror`. No se debe incluir `main()` porque el harness proporciona el suyo. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, compiladores y administración de registros. |
| **Especificación (E)** | Implementar `ranuras_derrame(int vivas, int registros)` para calcular la diferencia entre valores vivos y registros disponibles, devolviendo cero cuando no se necesitan ranuras. Implementar `victima_desalojo(const int *proximos, int n)` para seleccionar el índice con el próximo uso más lejano. Si hay empate, debe ganar el índice menor. Si el arreglo es NULL o está vacío, debe devolver -1. |
| **Output (O)** | Código modular en C, respetando exactamente las firmas del encabezado, sin función `main()`, compatible con GCC y acompañado de un análisis de complejidad. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores y administración de registros.

CONTEXTO:
Estoy trabajando en la Sesión 33 de Lenguajes y Autómatas II. El programa se compila en C11 con GCC utilizando las opciones -Wall -Wextra -Werror. Debes respetar el contrato definido en api_sesion33.h y no incluir una función main().

ESPECIFICACIÓN:
1. Implementa int ranuras_derrame(int vivas, int registros).
   - Si vivas es mayor que registros, devuelve la diferencia vivas - registros.
   - Si vivas es menor o igual que registros, devuelve 0.

2. Implementa int victima_desalojo(const int *proximos, int n).
   - Debe seleccionar el índice cuyo próximo uso sea el más lejano, es decir, el valor numérico más grande del arreglo.
   - Si existen varios valores máximos iguales, debe devolver el índice menor.
   - Si el arreglo es NULL o n es menor o igual que cero, debe devolver -1.

RESTRICCIONES:
- Respeta exactamente las firmas de las funciones.
- No agregues main().
- No utilices bibliotecas no estándar.
- Evita accesos fuera de los límites del arreglo.
- El código debe compilar sin advertencias con las opciones indicadas.

OUTPUT:
Devuelve únicamente el código completo en C y explica brevemente la complejidad temporal y espacial de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion33.h"
#include <stddef.h>

/**
 * @brief Calcula el numero de ranuras de derrame necesarias.
 *
 * @param vivas Cantidad de variables vivas en el punto del programa.
 * @param registros Cantidad de registros fisicos disponibles.
 * @return int El numero de ranuras necesarias en el frame de activacion.
 */
int ranuras_derrame(int vivas, int registros) {
    if (vivas <= registros) {
        return 0;
    }
    return vivas - registros;
}

/**
 * @brief Selecciona la victima de desalojo utilizando la heuristica Belady (proximo uso mas lejano).
 *
 * @param proximos Arreglo con la distancia al siguiente uso de cada variable.
 * @param n Tamano del arreglo de proximos usos.
 * @return int Indice de la variable victima, o -1 en caso de error o arreglo vacio.
 */
int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) {
        return -1;
    }

    int max_idx = 0;
    int max_val = proximos[0];

    for (int i = 1; i < n; ++i) {
        if (proximos[i] > max_val) {
            max_val = proximos[i];
            max_idx = i;
        }
    }

    return max_idx;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* en los casos ejecutados.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar el código de la IA, observé que el harness comprueba el arreglo NULL con tamaño cero, pero no prueba por separado un arreglo válido con un tamaño negativo ni un arreglo vacío con tamaño cero. La implementación sí contempla esos casos mediante la condición `proximos == NULL || n <= 0`, por lo que devuelve -1 sin intentar acceder al arreglo.
>
> También identifiqué que las pruebas no comprueban directamente un arreglo con valores negativos ni un arreglo de un solo elemento. Aunque el código debería manejar esos casos porque inicializa el máximo con el primer elemento y después recorre los demás, considero que sería bueno agregarlos como pruebas adicionales. No fue necesario modificar la implementación de la IA, ya que los seis casos del harness se ejecutaron correctamente y la comparación estricta con `>` conserva el índice menor cuando hay empate.
>
> En cuanto a la complejidad, `ranuras_derrame()` trabaja en tiempo constante O(1), mientras que `victima_desalojo()` recorre el arreglo una sola vez, por lo que tiene complejidad O(n) y utiliza espacio adicional O(1). El código no realiza reservas dinámicas de memoria.

---
**Firma digital:** josue6martin
