
# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Josue Efrain Martin Pool  
**Matrícula:** 24531353  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al desarrollar la función manualmente, la parte que más trabajo me costó fue organizar el recorrido del programa para que pudiera reconocer cuándo era una asignación y cuándo debía ejecutar un `return`. También tuve que cuidar que las variables conservaran su valor después de asignarlas y que una variable que todavía no estuviera definida regresara cero. Otra dificultad fue separar correctamente las expresiones y reconocer los operadores permitidos (+, - y *), sin perder la posición dentro del texto fuente. Además, tuve que considerar el límite de 16 variables y el tamaño de 16 caracteres para guardar sus nombres, evitando escribir fuera de los arreglos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC sin bibliotecas externas, compilación con `-Wall -Wextra -Werror`. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y desarrollo de compiladores. |
| **Especificación (E)** | Implementar `ejecutar_programa(const char *fuente)` para interpretar un mini lenguaje de asignaciones y `return`. Debe reconocer variables, números y los operadores +, - y *. Las variables no asignadas valen cero, las asignaciones conservan sus valores y el programa termina al encontrar `return`. Si la fuente es NULL, está vacía o no contiene return, debe devolver cero. |
| **Output (O)** | Código C modular, sin `main()`, respetando la firma de `api_sesion40.h`, con manejo de variables y análisis de complejidad. |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en C y desarrollo de compiladores.

Contexto:
Estoy trabajando en la Sesión 40 de Lenguajes y Autómatas II. Necesito implementar la función ejecutar_programa() para completar un compilador modular que interprete un mini lenguaje de asignaciones y return. El proyecto utiliza C11 y GCC, sin bibliotecas externas, y se compila con -Wall -Wextra -Werror.

Rol:
Responde como un ingeniero de software con experiencia en análisis léxico, interpretación de expresiones y administración de memoria.

Especificación:
Implementa exactamente la siguiente función:
long ejecutar_programa(const char *fuente);

Requisitos:
1. Recorrer el texto fuente de principio a fin.
2. Reconocer asignaciones con el formato nombre = expresión.
3. Reconocer la instrucción return y devolver el resultado de su expresión.
4. Permitir los operadores +, - y *, con un solo operador por expresión.
5. Las variables deben conservar su valor después de ser asignadas.
6. Las variables que no hayan sido asignadas deben valer cero.
7. Si una variable se asigna nuevamente, actualizar su valor.
8. Utilizar una tabla de máximo 16 variables, respetando el tamaño de nombre declarado en la estructura Variable.
9. Si la fuente es NULL, está vacía o no contiene return, devolver cero.
10. No agregar main(), porque el harness proporciona esa función.
11. Respetar la interfaz declarada en api_sesion40.h.

Output:
Entrega código C modular y compatible con el harness. Utiliza funciones auxiliares para analizar identificadores, átomos y expresiones. Evita accesos fuera de los límites de los arreglos y explica la complejidad temporal y espacial de la implementación.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion40.h"
#include <stdio.h>
#include <string.h>
#include <ctype.h>

/* Funciones auxiliares de parseo y analisis de tokens */
static const char *saltar_espacios(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r') p++;
    return p;
}

static int es_inicio_identificador(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

static int es_caracter_identificador(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

static const char *analizar_identificador(const char *p, char *destino, int limite) {
    int len = 0;
    while (es_caracter_identificador(*p)) {
        if (len < limite - 1) {
            destino[len++] = *p;
        }
        p++;
    }
    destino[len] = '\0';
    return p;
}

static long obtener_valor_variable(const Variable *tabla, int total, const char *nombre) {
    for (int i = 0; i < total; i++) {
        if (strcmp(tabla[i].nombre, nombre) == 0) {
            return tabla[i].valor;
        }
    }
    return 0;
}

static const char *analizar_atomo(const char *p, const Variable *tabla, int total, long *valor) {
    p = saltar_espacios(p);
    int signo = 1;

    if (*p == '+' || *p == '-') {
        if (*p == '-') signo = -1;
        p++;
        p = saltar_espacios(p);
    }

    if (isdigit((unsigned char)*p)) {
        long v = 0;
        while (isdigit((unsigned char)*p)) {
            v = v * 10 + (*p - '0');
            p++;
        }
        *valor = signo * v;
        return p;
    }

    if (es_inicio_identificador(*p)) {
        char nombre[16];
        p = analizar_identificador(p, nombre, 16);
        *valor = signo * obtener_valor_variable(tabla, total, nombre);
        return p;
    }

    *valor = 0;
    return p;
}

static long evaluar_expresion(const char *p, const Variable *tabla, int total, const char **final_expr) {
    long operando_izq = 0;
    long operando_der = 0;

    p = analizar_atomo(p, tabla, total, &operando_izq);
    p = saltar_espacios(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char operador = *p;
        p++;
        p = analizar_atomo(p, tabla, total, &operando_der);

        if (operador == '+') operando_izq += operando_der;
        else if (operador == '-') operando_izq -= operando_der;
        else if (operador == '*') operando_izq *= operando_der;
    }

    *final_expr = p;
    return operando_izq;
}

long ejecutar_programa(const char *fuente) {
    if (!fuente) return 0;

    Variable variables[16];
    int num_variables = 0;
    const char *p = fuente;

    while (*p != '\0') {
        p = saltar_espacios(p);
        if (*p == '\0') break;

        char id_aux[16];
        const char *sgte = analizar_identificador(p, id_aux, 16);

        if (strcmp(id_aux, "return") == 0) {
            const char *fin_expr = NULL;
            return evaluar_expresion(sgte, variables, num_variables, &fin_expr);
        } else {
            p = saltar_espacios(sgte);
            if (*p == '=') {
                p++;
                const char *fin_expr = NULL;
                long valor_calculado = evaluar_expresion(p, variables, num_variables, &fin_expr);

                int idx = -1;
                for (int i = 0; i < num_variables; i++) {
                    if (strcmp(variables[i].nombre, id_aux) == 0) {
                        idx = i;
                        break;
                    }
                }

                if (idx != -1) {
                    variables[idx].valor = valor_calculado;
                } else if (num_variables < 16) {
                    strncpy(variables[num_variables].nombre, id_aux, 15);
                    variables[num_variables].nombre[15] = '\0';
                    variables[num_variables].valor = valor_calculado;
                    num_variables++;
                }
                p = fin_expr;
            }
        }

        p = saltar_espacios(p);
        if (*p == ';') {
            p++;
        }
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Seis programas representativos (la batería de 10 va en el proyecto).

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

*Compilación:* GCC 13.3.0 (Ubuntu 24.04.1), con las opciones `-std=c11 -Wall -Wextra -Werror`.

- [x] El recorrido respeta el orden de las asignaciones y resuelve variables ya definidas.
- [x] El return devuelve el valor de la expresión y termina el programa.
- [x] Las variables no asignadas valen cero y el caso NULL devuelve cero.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código de la IA, encontré que hay algunos casos que no están cubiertos por las seis pruebas del harness. Por ejemplo, los nombres de variables que superan los 15 caracteres se guardan recortados, lo que podría provocar que dos variables diferentes terminen siendo tratadas como si fueran la misma. También observé que la tabla solo permite guardar 16 variables y, cuando se supera ese límite, las nuevas asignaciones simplemente no se almacenan. Otro detalle es que no se comprueba si una operación matemática puede provocar un desbordamiento de tipo `long`. 
>
> Para la auditoría, identifiqué estos puntos como mejoras pendientes y propuse agregar validaciones para los nombres, pruebas con más de 16 variables y casos con números muy grandes. Aunque el harness terminó con 6/6 pruebas superadas, considero que todavía es importante revisar esos escenarios antes de afirmar que el intérprete funciona correctamente con cualquier programa. En cuanto al rendimiento, la búsqueda de variables es lineal, pero como la tabla está limitada a 16 elementos, el consumo de memoria se mantiene constante y no se utiliza memoria dinámica.

---
**Firma digital:** josue6martin
