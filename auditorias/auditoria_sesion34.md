
# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar esta parte manualmente, tuve que entender cómo calcular el espacio que necesita una función en la pila sin desperdiciar memoria. El problema fue considerar que cada registro callee-saved que ya se guardó ocupa 8 bytes y que también se debe tomar en cuenta la alineación de 16 bytes. Para resolverlo, primero calculé los bytes ocupados por los registros guardados y después fui aumentando el espacio de las variables locales hasta que la suma quedara alineada correctamente. También tuve que validar que los valores negativos devolvieran -1 y que el epílogo regresara exactamente la instrucción `leave; ret`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC, utilizando las funciones declaradas en `api_sesion34.h`, con compilación mediante `-Wall -Wextra -Werror`. No se debe incluir `main()` porque el harness proporciona el suyo. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, arquitectura x86-64 y compiladores. |
| **Especificación (E)** | Implementar `marco_alineado(int locales, int callee_saved)` para calcular el tamaño mínimo que debe reservarse en la pila, considerando 8 bytes por cada registro callee-saved y una alineación de 16 bytes. Si alguno de los parámetros es negativo, devolver -1. Implementar `epilogo(void)` para devolver exactamente la cadena `leave; ret`. |
| **Output (O)** | Código modular en C, respetando las firmas originales, sin función `main()`, compatible con GCC y con una explicación de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en arquitectura x86-64,
convenciones de llamada y desarrollo de compiladores.

CONTEXTO:
Estoy trabajando en la Sesión 34 de Lenguajes y Autómatas II. Necesito
implementar dos funciones en C11 utilizando GCC. El código debe respetar
exactamente las firmas declaradas en api_sesion34.h y compilar con
-Wall -Wextra -Werror. No debes incluir main().

ESPECIFICACIÓN:

1. Implementa:
   int marco_alineado(int locales, int callee_saved);

   - locales representa los bytes necesarios para variables locales.
   - Cada registro callee-saved guardado ocupa 8 bytes.
   - El prólogo ya guardó RBP y los registros callee-saved.
   - Calcula el menor tamaño N que cubra las variables locales y que,
     sumado a los bytes de los registros guardados, deje la pila alineada
     a un múltiplo de 16 bytes.
   - Si locales o callee_saved son negativos, devuelve -1.

2. Implementa:
   const char *epilogo(void);

   - Debe devolver exactamente la cadena "leave; ret".
   - No agregues espacios ni texto adicional.

RESTRICCIONES:
- Respeta las firmas del archivo api_sesion34.h.
- No incluyas main().
- No utilices bibliotecas no estándar.
- Evita operaciones innecesarias.
- El código debe compilar sin advertencias.

OUTPUT:
Devuelve únicamente el código completo en C y explica brevemente
la complejidad temporal y espacial de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    // Validación estricta del contrato de la API
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    // Cada registro callee-saved guardado consume 8 bytes en el stack frame
    int bytes_callee = callee_saved * 8;

    // Para que el stack final quede alineado a 16 bytes:
    // (bytes_callee + N) % 16 == 0
    // Por lo tanto, necesitamos que (bytes_callee + N) sea el múltiplo de 16
    // inmediatamente superior o igual a (bytes_callee + locales).
    int espacio_necesario = bytes_callee + locales;

    // Alineación hacia arriba a múltiplo de 16: (X + 15) & ~15
    int espacio_alineado = (espacio_necesario + 15) & ~15;

    // El tamaño del marco (N) a restar a RSP es la diferencia restante
    int n = espacio_alineado - bytes_callee;

    return n;
}

const char *epilogo(void) {
    // Retorna la secuencia compacta de epílogo estándar en x86_64
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* en los casos ejecutados.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar el código de la IA, observé que el harness comprueba valores negativos para `locales`, pero no prueba el caso en que `callee_saved` sea negativo. La implementación sí contempla esa situación porque valida ambos parámetros al inicio.
>
> También noté que no se prueban cantidades muy grandes de bytes o de registros guardados. En esos casos, las operaciones `callee_saved * 8` y `espacio_necesario + 15` podrían provocar un desbordamiento de un entero. La IA no agregó una validación para esos límites. Para una versión más robusta, se tendría que comprobar que los cálculos no superen el valor máximo permitido por `int` antes de realizarlos.
>
> No modifiqué el código porque los seis casos proporcionados por el harness se ejecutaron correctamente. La función `marco_alineado()` tiene complejidad O(1) en tiempo y O(1) en espacio, ya que realiza operaciones aritméticas sin ciclos. La función `epilogo()` también trabaja en tiempo y espacio constante, pues únicamente devuelve una cadena fija.

---
**Firma digital:** josue6martin
