# Proceso de Compilación

**Expresión:** `x := 1 + a + (b * c) + 3`

---

## 1. Parseo (Lectura del código fuente)

También llamado **análisis de entrada**, es el paso más bajo del compilador.
El compilador **no recibe palabras**, sino una **secuencia de caracteres**.

> **Objetivo:**
> Identificar los **límites de las palabras** (tokens potenciales) usando **delimitadores** como espacios, comas, puntos y comas, o paréntesis.

**Ejemplo:**

```
x := 1 + a + (b * c) + 3
```

El parser lee carácter por carácter:

| Paso | Carácter |
|:----:|:--------:|
| 1 | `x` |
| 2 | ` ` (espacio) |
| 3 | `:` |
| 4 | `=` |
| 5 | ` ` (espacio) |
| 6 | `1` |
| 7 | ` ` (espacio) |
| 8 | `+` |
| 9 | ` ` (espacio) |
| 10 | `a` |
| 11 | ` ` (espacio) |
| 12 | `+` |
| 13 | ` ` (espacio) |
| 14 | `(` |
| 15 | `b` |
| 16 | ` ` (espacio) |
| 17 | `*` |
| 18 | ` ` (espacio) |
| 19 | `c` |
| 20 | `)` |
| 21 | ` ` (espacio) |
| 22 | `+` |
| 23 | ` ` (espacio) |
| 24 | `3` |
| 25 | fin de línea |

**Lexemas identificados:**
x := 1 + a + ( b * c ) + 3

 En esta etapa **no se evalúa nada**, solo se **segmenta** el flujo de caracteres en **palabras válidas (lexemas)**.

---


## 2. Análisis Lexicográfico

El **análisis léxico** toma los lexemas identificados y los clasifica en **tokens** usando las tablas de referencia.

>**Objetivo:**
> Convertir la secuencia de lexemas en una **secuencia de tokens** (unidades mínimas con significado).

---

### Tablas consultadas

#### a) Tabla fija (Palabras reservadas y operadores)

| Código | Token | Tipo |
|:------:|:-----:|:----:|
| 1 | `var` | palabra reservada |
| 2 | `proc` | palabra reservada |
| 3 | `begin` | palabra reservada |
| 4 | `end` | palabra reservada |
| 5 | `integer` | palabra reservada |
| 6 | `char` | palabra reservada |
| 7 | `real` | palabra reservada |
| 101 | `:=` | operador |
| 102 | `+` | operador |
| 103 | `-` | operador |
| 104 | `*` | operador |
| 105 | `/` | operador |
| 106 | `=` | operador |
| 107 | `<` | operador |
| 108 | `>` | operador |
| 109 | `<=` | operador |
| 110 | `>=` | operador |
| 111 | `<>` | operador |
| 112 | `and` | operador |
| 113 | `or` | operador |
| 114 | `not` | operador |
| 201 | `:` | delimitador |
| 202 | `;` | delimitador |
| 203 | `(` | delimitador |
| 204 | `)` | delimitador |

#### b) Tabla variable (Identificadores y constantes)

| Posición | Token | Lexema Original | Tipo | Valor |
|:--------:|:-----:|:---------------:|:----:|:-----:|
| 10635 | ID | `x` | integer | None |
| 10026 | ID | `a` | integer | None |
| 10211 | ID | `b` | integer | None |
| 10405 | ID | `c` | integer | None |
| 10887 | CONST | `1` | integer | 1 |
| 10197 | CONST | `3` | integer | 3 |

---

### Secuencia de Tokens Generada

| Token | Lexema | Posición/Valor |
|:------|:-------|:--------------:|
| ID | `x` | 10635 |
| OP | `:=` | 101 |
| CONST | `1` | 1 |
| OP | `+` | 102 |
| ID | `a` | 10026 |
| OP | `+` | 102 |
| DELIM | `(` | 203 |
| ID | `b` | 10211 |
| OP | `*` | 104 |
| ID | `c` | 10405 |
| DELIM | `)` | 204 |
| OP | `+` | 102 |
| CONST | `3` | 3 |

---

### Resultado del análisis léxico:

Se ha generado una secuencia de **tokens** clasificados según su tipo y posición en las tablas.
Cada token representa una unidad léxica con significado específico en el lenguaje.

---


## 3. Análisis Sintáctico

### 3.1. Generación del Árbol de Sintaxis Abstracta (AST)

**Nota Didáctica:** En un compilador real, el AST se construye usando los tokens identificados (ID, CONST, OP, etc.). 
Para fines educativos, mostramos también los lexemas originales entre paréntesis.

**Notación Postfija intermedia:** `x 1 a + b c * + 3 + :=`

```mermaid
graph TD
    N10(('OP: :='))
    N0(['ID: x'])
    N10 --> N0
    N9(('OP: +'))
    N7(('OP: +'))
    N3(('OP: +'))
    N1(['CONST: 1'])
    N3 --> N1
    N2(['ID: a'])
    N3 --> N2
    N7 --> N3
    N6(('OP: *'))
    N4(['ID: b'])
    N6 --> N4
    N5(['ID: c'])
    N6 --> N5
    N7 --> N6
    N9 --> N7
    N8(['CONST: 3'])
    N9 --> N8
    N10 --> N9
```

**Leyenda:**
- `OP: +` → Token de operador con lexema '+'
- `ID: x` → Token de identificador con lexema 'x'
- `CONST: 1` → Token de constante con valor '1'


### 3.2. Comprobación Sintáctica / Árbol de Derivación

**Nota Didáctica:** Esta fase utiliza un **autómata de parsing** (analizador sintáctico) que 
procesa la secuencia de tokens según las reglas gramaticales definidas. El árbol de derivación 
muestra cómo los tokens se organizan según la gramática del lenguaje.

**Proceso:**
1. Se toma la secuencia de tokens del análisis léxico
2. El autómata aplica reglas gramaticales (S → ID := E, E → E + T, etc.)
3. Se construye el árbol de derivación mostrando la estructura gramatical

La secuencia de tokens es válida según la gramática. Se genera el siguiente árbol de derivación:

```mermaid
graph TD
    n0['S'] --- n1['ID']
    n0['S'] --- n3[':=']
    n0['S'] --- n23['F']
    n1['ID'] --- n2['x']
    n23['F'] --- n12['F']
    n23['F'] --- n24['+']
    n23['F'] --- n25['I']
    n12['F'] --- n7['F']
    n12['F'] --- n13['+']
    n12['F'] --- n14['I']
    n25['I'] --- n26['NUM']
    n7['F'] --- n4['I']
    n7['F'] --- n8['+']
    n7['F'] --- n9['I']
    n14['I'] --- n18['G']
    n26['NUM'] --- n27['3']
    n4['I'] --- n5['NUM']
    n9['I'] --- n10['ID']
    n18['G'] --- n15['I']
    n18['G'] --- n19['*']
    n18['G'] --- n20['I']
    n5['NUM'] --- n6['1']
    n10['ID'] --- n11['a']
    n15['I'] --- n16['ID']
    n20['I'] --- n21['ID']
    n16['ID'] --- n17['b']
    n21['ID'] --- n22['c']
```

**Explicación:** Cada nodo representa un símbolo gramatical, mostrando cómo los tokens 
se agrupan para formar expresiones válidas según las reglas del lenguaje.


## 4. Análisis Semántico

**Nota Didáctica:** El análisis semántico utiliza la información de **tokens y tipos** 
para verificar la compatibilidad de tipos y operaciones. Se trabaja con:
- Tokens identificados (ID, CONST, etc.)
- Tabla de símbolos (tipos, direcciones)
- Sistema de tipos para verificar operaciones

Se verifica la compatibilidad de tipos recorriendo el AST anotado. Cada nodo muestra:
- **Token/Valor**: El elemento léxico
- **Tipo**: El tipo inferido (integer, real, boolean, etc.)
- **Modo**: Direccionamiento (immediate, direct, register)
- **Addr**: Dirección de memoria (para variables)

```mermaid
graph TD
    classDef error fill:#ffdddd,stroke:#d44,stroke-width:2px;
    classDef default fill:#ddffdd,stroke:#4d4,stroke-width:2px;
    classDef immediate fill:#ddddff,stroke:#44d,stroke-width:2px;
    N10["<b>:=</b><br/><i>integer</i><br/>Modo: direct"]:::default
    N0["<b>x</b><br/><i>integer</i><br/>Modo: direct<br/>Addr: 1000"]:::default
    N10 --> N0
    N9["<b>+</b><br/><i>integer</i><br/>Modo: register"]:::default
    N7["<b>+</b><br/><i>integer</i><br/>Modo: register"]:::default
    N3["<b>+</b><br/><i>integer</i><br/>Modo: register"]:::default
    N1["<b>1</b><br/><i>integer</i><br/>Modo: immediate"]:::immediate
    N3 --> N1
    N2["<b>a</b><br/><i>integer</i><br/>Modo: direct<br/>Addr: 1004"]:::default
    N3 --> N2
    N7 --> N3
    N6["<b>*</b><br/><i>integer</i><br/>Modo: register"]:::default
    N4["<b>b</b><br/><i>integer</i><br/>Modo: direct<br/>Addr: 1008"]:::default
    N6 --> N4
    N5["<b>c</b><br/><i>integer</i><br/>Modo: direct<br/>Addr: 100C"]:::default
    N6 --> N5
    N7 --> N6
    N9 --> N7
    N8["<b>3</b><br/><i>integer</i><br/>Modo: immediate"]:::immediate
    N9 --> N8
    N10 --> N9
```

### Tablas de operadores

**Tabla de \+**

|          | integer | real | char | boolean | string |
|:---------|:---:|:---:|:---:|:---:|:---:|
| **integer** | integer | real | — | — | — |
| **real** | real | real | — | — | — |
| **char** | — | — | — | — | — |
| **boolean** | — | — | — | — | — |
| **string** | — | — | — | — | string |

**Tabla de \***

|          | integer | real | char | boolean | string |
|:---------|:---:|:---:|:---:|:---:|:---:|
| **integer** | integer | real | — | — | — |
| **real** | real | real | — | — | — |
| **char** | — | — | — | — | — |
| **boolean** | — | — | — | — | — |
| **string** | — | — | — | — | — |



### Resumen de Tipos en la Expresión

- **integer**: 11 ocurrencias


## 5. Síntesis (Generación de Código Intermedio)

### Notación Postfija (Polaca Inversa)
`x 1 a + b c * + 3 + :=`

### Tripletas
La expresión se traduce en la siguiente secuencia de instrucciones de tres direcciones:

| # | Operador | Operando 1 | Operando 2 |
|---|----------|------------|------------|
|(0)| `+`     | `1`     | `a`     |
|(1)| `*`     | `b`     | `c`     |
|(2)| `+`     | `(0)`     | `(1)`     |
|(3)| `+`     | `(2)`     | `3`     |
|(4)| `:=`     | `x`     | `(3)`     |

# Conclusión

El proceso de compilación consta de **etapas secuenciales**, donde cada una garantiza la corrección del código antes de pasar a la siguiente:

| Etapa | Propósito | Ejemplo |
|:------|:----------|:--------|
| **Parseo** | Lee caracteres y forma palabras | `x := 1 + a + (b * c) + 3` |
| **Análisis Léxico** | Clasifica tokens | `ID`, `NUM`, `+`, `*`, `:=` |
| **Análisis Sintáctico** | Verifica reglas gramaticales | Árbol de expresión |
| **Análisis Semántico** | Verifica tipos y operaciones | Error o validación de tipos |
| **Síntesis** | Genera código intermedio | Tripletas o cuádruplas |

---
