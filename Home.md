# 1).Pseudocódigo de los métodos identificados

## Métodos identificados:
- **esMayorDeEdad()**
- **esEuropea()**
- **puedeMatricularseEnDoctorado()**

## Pseudocódigo:

### esMayorDeEdad()
**Input:** `fechaNacimiento` (LocalDate)  
**Output:** `boolean`  

**Pseudocódigo:**

```plaintext
Begin
    Calcular años = Fecha actual - fechaNacimiento
    Si años >= 18 entonces
        Retornar Verdadero
    Sino
        Retornar Falso
End

### esEuropea()
**Input:** `nacionalidad` (String)  
**Output:** `boolean`  

**Pseudocódigo:**
```plaintext
Begin
    Crear una lista de códigos europeos permitidos
    Si nacionalidad está en la lista entonces
        Retornar Verdadero
    Sino
        Retornar Falso
End

### puedeMatricularseEnDoctorado()
**Input:** `titulación` (String)  
**Output:** `boolean`  

**Pseudocódigo:**
```plaintext
Begin
    Si titulacion es "Master" o "Doctorado" (case insensitive) entonces
        Retornar Verdadero
    Sino
        Retornar Falso
End

# 2).Variables relevantes para probar los métodos

Las variables clave para probar el funcionamiento del programa (y en particular los métodos **esMayorDeEdad**, **esEuropea**, y **puedeMatricularseEnDoctorado**) son:

1. **Nombre** (Cadena de texto)  
   - Se usa solo para mostrar en la salida, no influye en la lógica.

2. **Apellidos** (Cadena de texto)  
   - Similar al nombre, se usa para la salida.

3. **Fecha de nacimiento** (Fecha)  
   - Esta variable es esencial para determinar si la persona es mayor de edad.

4. **Nacionalidad** (Código de país)  
   - Es crucial para determinar si la persona es europea o no.

5. **Titulación** (Cadena de texto)  
   - Es importante para saber si la persona puede matricularse en un doctorado.

6. **Certificación de inglés** (Cadena de texto)  
   - Aunque no es usada en los métodos actuales, podría ser útil para futuras validaciones o pruebas.

7. **Teléfono** (Número entero)  
   - Utilizado para las pruebas de entrada, pero no impacta directamente en los métodos.

8. **Correo electrónico** (Cadena de texto)  
   - Similar al teléfono, no impacta en la lógica de los métodos.

#3). Valores de prueba para las variables

Para cada técnica vista en teoría (**combinatoria**, **each-use**, y **pairwise**), los valores de prueba pueden ser definidos como sigue:

## Combinatoria
Consideramos todas las combinaciones posibles de los valores de las variables. Para simplificar, listamos los valores posibles para cada variable:

- **Fecha de nacimiento:**
  - Año de nacimiento para personas mayores y menores de edad.  
    Ejemplo: `2000` (mayor de edad) y `2010` (menor de edad).

- **Nacionalidad:**
  - Puede ser uno de los países europeos o no europeo.  
    Ejemplo: `"ESP"`, `"FRA"`, `"USA"`.

- **Titulación:**
  - `"Master"`, `"Doctorado"`, `"NULO"`.

- **Certificación de inglés:**
  - `"A1"`, `"A2"`, `"B1"`, `"B2"`, `"C1"`, `"C2"`, `"NULO"`.

---

## Each-use (Cada valor una vez)
Buscamos cubrir al menos una vez cada valor posible de cada variable, independientemente de las combinaciones:

- **Fecha de nacimiento:**
  - Un caso con mayor de 18 años (ejemplo: `2000`) y uno con menor de 18 años (ejemplo: `2010`).

- **Nacionalidad:**
  - Ejemplo: `"ESP"`, `"USA"` (cubre un país europeo y uno no europeo).

- **Titulación:**
  - Ejemplo: `"Master"`, `"NULO"` (cubre los dos extremos de la variable).

- **Certificación de inglés:**
  - Ejemplo: `"C1"`, `"NULO"` (cubre el nivel más alto y el caso de no tener certificación).

---

## Pairwise (Combinación por pares)
En esta técnica, cubrimos todas las combinaciones de pares de valores entre las variables:

- **Fecha de nacimiento y Nacionalidad:**
  - Ejemplo: `(Mayor de 18 años, "ESP")` y `(Menor de 18 años, "USA")`.

- **Titulación y Certificación de inglés:**
  - Ejemplo: `("Master", "B2")` y `("Doctorado", "NULO")`.

En la cobertura **pairwise**, el número de casos se reduce significativamente, ya que solo necesitamos cubrir todas las combinaciones de pares posibles entre las variables.

#4). Valores de prueba para las variables

Para cada técnica vista en teoría (**combinatoria**, **each-use**, y **pairwise**), los valores de prueba pueden ser definidos como sigue:

## Combinatoria
Consideramos todas las combinaciones posibles de los valores de las variables. Para simplificar, listamos los valores posibles para cada variable:

- **Fecha de nacimiento:**
  - Año de nacimiento para personas mayores y menores de edad.  
    Ejemplo: `2000` (mayor de edad) y `2010` (menor de edad).

- **Nacionalidad:**
  - Puede ser uno de los países europeos o no europeo.  
    Ejemplo: `"ESP"`, `"FRA"`, `"USA"`.

- **Titulación:**
  - `"Master"`, `"Doctorado"`, `"NULO"`.

- **Certificación de inglés:**
  - `"A1"`, `"A2"`, `"B1"`, `"B2"`, `"C1"`, `"C2"`, `"NULO"`.

---

## Each-use (Cada valor una vez)
Buscamos cubrir al menos una vez cada valor posible de cada variable, independientemente de las combinaciones:

- **Fecha de nacimiento:**
  - Un caso con mayor de 18 años (ejemplo: `2000`) y uno con menor de 18 años (ejemplo: `2010`).

- **Nacionalidad:**
  - Ejemplo: `"ESP"`, `"USA"` (cubre un país europeo y uno no europeo).

- **Titulación:**
  - Ejemplo: `"Master"`, `"NULO"` (cubre los dos extremos de la variable).

- **Certificación de inglés:**
  - Ejemplo: `"C1"`, `"NULO"` (cubre el nivel más alto y el caso de no tener certificación).

---

## Pairwise (Combinación por pares)
En esta técnica, cubrimos todas las combinaciones de pares de valores entre las variables:

- **Fecha de nacimiento y Nacionalidad:**
  - Ejemplo: `(Mayor de 18 años, "ESP")` y `(Menor de 18 años, "USA")`.

- **Titulación y Certificación de inglés:**
  - Ejemplo: `("Master", "B2")` y `("Doctorado", "NULO")`.

En la cobertura **pairwise**, el número de casos se reduce significativamente, ya que solo necesitamos cubrir todas las combinaciones de pares posibles entre las variables.

#5). Conjunto de casos de prueba para cumplir con Each Use (Cada valor una vez)

El objetivo de la cobertura **"Each Use"** (o **"Every Use"**) es asegurar que cada valor posible de una variable o condición se pruebe al menos una vez. En este caso, debemos cubrir los valores posibles de las variables de entrada utilizadas en el programa y asegurarnos de que cada valor se emplee al menos una vez en los casos de prueba.

## Variables y sus valores:
1. **Nacionalidad** (10 valores):  
   `ESP`, `FRA`, `DEU`, `ITA`, `POR`, `NLD`, `BEL`, `LUX`, `CHE`, `AUT`

2. **Certificación de inglés** (7 valores):  
   `NULO`, `A1`, `A2`, `B1`, `B2`, `C1`, `C2`

3. **Edad** (2 valores):  
   - Mayor de 18  
   - Menor de 18

4. **Titulación** (3 valores):  
   `NULO`, `Máster`, `Doctorado`

---

## Conjunto de casos de prueba para Each Use:
| Caso de prueba | Nacionalidad | Certificación Inglés | Edad          | Titulación |
|----------------|--------------|-----------------------|---------------|------------|
| Caso 1         | ESP          | NULO                 | Mayor         | NULO       |
| Caso 2         | FRA          | A1                   | Menor         | Máster     |
| Caso 3         | DEU          | A2                   | Mayor         | Doctorado  |
| Caso 4         | ITA          | B1                   | Menor         | NULO       |
| Caso 5         | POR          | B2                   | Mayor         | Máster     |
| Caso 6         | NLD          | C1                   | Menor         | Doctorado  |
| Caso 7         | BEL          | C2                   | Mayor         | NULO       |
| Caso 8         | LUX          | NULO                 | Menor         | Máster     |
| Caso 9         | CHE          | A1                   | Mayor         | Doctorado  |
| Caso 10        | AUT          | A2                   | Menor         | NULO       |

---

## Explicación del conjunto de pruebas:
El conjunto de pruebas ha sido diseñado de forma que cada valor de las variables se utiliza al menos una vez en el conjunto de casos de prueba.  

- Cada caso de prueba cubre una combinación única de valores para las variables **Nacionalidad**, **Certificación de inglés**, **Edad** y **Titulación**.  
- Esto asegura que cada uno de los valores de entrada se utilice al menos una vez en el conjunto de pruebas, cumpliendo así el principio de **"Each Use"** o **"Cada valor una vez"**.

#6). Conjuntos de pruebas para alcanzar cobertura pairwise

La cobertura **pairwise** busca cubrir todas las combinaciones posibles de pares de valores entre las variables de entrada. El objetivo es asegurar que todas las interacciones entre dos factores sean probadas al menos una vez.

## Variables de entrada relevantes
Las variables que influencian las decisiones del programa son:

- **Nacionalidad:**  
  España, Francia, Alemania, Italia, Portugal, Países Bajos, Bélgica, Luxemburgo, Suiza, Austria  
  (`ESP`, `FRA`, `DEU`, `ITA`, `POR`, `NLD`, `BEL`, `LUX`, `CHE`, `AUT`)

- **Certificación de inglés:**  
  `NULO`, `A1`, `A2`, `B1`, `B2`, `C1`, `C2`

- **Edad:**  
  - Mayor de 18 (derivada de la fecha de nacimiento)  
  - Menor de 18  

- **Titulación:**  
  `NULO`, `Máster`, `Doctorado`

Con estas variables, el número de combinaciones es elevado, pero utilizando el algoritmo **pairwise** podemos generar un conjunto mínimo de combinaciones que cubran todas las combinaciones de pares.

---

## Variables y sus valores
1. **Nacionalidad** (10 valores):  
   `ESP`, `FRA`, `DEU`, `ITA`, `POR`, `NLD`, `BEL`, `LUX`, `CHE`, `AUT`

2. **Certificación de inglés** (7 valores):  
   `NULO`, `A1`, `A2`, `B1`, `B2`, `C1`, `C2`

3. **Edad** (2 valores):  
   - Mayor de 18  
   - Menor de 18  

4. **Titulación** (3 valores):  
   `NULO`, `Máster`, `Doctorado`

---

## Ejemplo de combinaciones pairwise generadas
Con el algoritmo **PICT2**, podemos generar un conjunto de pruebas que minimiza el número de casos, pero asegura que todos los pares se prueben. Algunas combinaciones posibles son:

| Nacionalidad | Certificación Inglés | Edad         | Titulación  |
|--------------|-----------------------|--------------|-------------|
| ESP          | NULO                 | Mayor        | NULO        |
| FRA          | A1                   | Menor        | Máster      |
| DEU          | B2                   | Mayor        | Doctorado   |
| ITA          | C1                   | Menor        | Máster      |
| POR          | NULO                 | Mayor        | Doctorado   |
| NLD          | A2                   | Menor        | NULO        |
| BEL          | B1                   | Mayor        | Máster      |
| LUX          | C2                   | Menor        | Doctorado   |
| CHE          | A1                   | Mayor        | Máster      |
| AUT          | B2                   | Menor        | NULO        |

---

## Explicación del conjunto de pruebas
Este conjunto de pruebas cubre todas las combinaciones posibles de pares de variables relevantes en el código.  

Al usar el algoritmo **pairwise**, logramos reducir significativamente el número de pruebas necesarias, mientras aseguramos que todas las interacciones entre pares de variables sean evaluadas al menos una vez.

#7). Conjunto de casos de prueba para cobertura de decisiones

La cobertura de decisiones se enfoca en asegurar que cada decisión dentro del código sea probada en todas sus posibles ramas. Es decir, para cada condicional (`if`, `switch`, etc.), debemos asegurarnos de que tanto la rama "verdadera" como la "falsa" se ejecuten.

---

## Decisiones relevantes en el código

- **Es mayor de edad:**
   if (Period.between(fechaNacimiento, LocalDate.now()).getYears() >= 18)
Esta decisión es "verdadera" si la persona tiene 18 años o más y "falsa" si tiene menos de 18 años.
- **Es europea:**
if (codigo.equalsIgnoreCase(nacionalidad))
Esta decisión es "verdadera" si el código de la nacionalidad está en la lista de países europeos.
-**Puede matricularse en un doctorado:**
if (titulacion.equalsIgnoreCase("Master") || titulacion.equalsIgnoreCase("Doctorado"))
Esta decisión es "verdadera" si la persona tiene una titulación de Máster o Doctorado, y "falsa" si tiene cualquier otra titulación o NULO.
# Casos de prueba

| Caso de prueba | Nacionalidad | Edad   | Titulación  | Resultado de "Es mayor de edad" | Resultado de "Es europea" | Resultado de "Puede matricularse en doctorado" |
|----------------|--------------|--------|-------------|----------------------------------|----------------------------|-----------------------------------------------|
| Caso 1         | ESP          | Mayor  | NULO        | Verdadero                       | Verdadero                 | Falso                                         |
| Caso 2         | FRA          | Menor  | Máster      | Falso                           | Verdadero                 | Verdadero                                     |
| Caso 3         | DEU          | Mayor  | Doctorado   | Verdadero                       | Verdadero                 | Verdadero                                     |
| Caso 4         | ITA          | Menor  | NULO        | Falso                           | Verdadero                 | Falso                                         |
| Caso 5         | POR          | Mayor  | NULO        | Verdadero                       | Verdadero                 | Falso                                         |
| Caso 6         | BEL          | Menor  | Doctorado   | Falso                           | Verdadero                 | Verdadero                                     |
| Caso 7         | NLD          | Mayor  | Máster      | Verdadero                       | Verdadero                 | Verdadero                                     |
| Caso 8         | CHE          | Menor  | NULO        | Falso                           | Verdadero                 | Falso                                         |
| Caso 9         | AUT          | Mayor  | Máster      | Verdadero                       | Verdadero                 | Verdadero                                     |
| Caso 10        | DEU          | Menor  | NULO        | Falso                           | Verdadero                 | Falso                                         |

Cada uno de estos casos cubre una decisión en las distintas ramas del programa. Es importante asegurarse de probar cada camino de cada condicional.

#8). Conjunto de casos de prueba para cobertura MC/DC (Modified Condition/Decision Coverage)

La cobertura MC/DC asegura que cada condición dentro de una decisión ha sido evaluada de manera independiente, es decir, se cubren todas las combinaciones donde una condición cambia su valor (de verdadero a falso) mientras que las demás condiciones permanecen constantes.

---

## Condiciones relevantes:
1. **Es mayor de edad**: Condición `fechaNacimiento >= 18 años`
2. **Es europea**: Condición `nacionalidad está en la lista de países europeos`
3. **Puede matricularse en doctorado**: Condición `titulación es "Máster" o "Doctorado"`

---

## Casos de prueba:
Para lograr MC/DC, necesitamos diseñar casos donde se pueda cambiar cada condición por sí sola. Aquí se presentan los casos que alcanzan esta cobertura:

| Caso de prueba | Nacionalidad | Edad   | Titulación  | Resultado de "Es mayor de edad" | Resultado de "Es europea" | Resultado de "Puede matricularse en doctorado" |
|----------------|--------------|--------|-------------|----------------------------------|----------------------------|-----------------------------------------------|
| Caso 1         | ESP          | Mayor  | NULO        | Verdadero                       | Verdadero                 | Falso                                         |
| Caso 2         | FRA          | Menor  | NULO        | Falso                           | Verdadero                 | Falso                                         |
| Caso 3         | DEU          | Mayor  | Doctorado   | Verdadero                       | Verdadero                 | Verdadero                                     |
| Caso 4         | ITA          | Menor  | NULO        | Falso                           | Verdadero                 | Falso                                         |
| Caso 5         | POR          | Mayor  | NULO        | Verdadero                       | Verdadero                 | Falso                                         |
| Caso 6         | BEL          | Menor  | Doctorado   | Falso                           | Verdadero                 | Verdadero                                     |
| Caso 7         | NLD          | Mayor  | Máster      | Verdadero                       | Verdadero                 | Verdadero                                     |
| Caso 8         | CHE          | Menor  | NULO        | Falso                           | Verdadero                 | Falso                                         |
| Caso 9         | AUT          | Mayor  | Doctorado   | Verdadero                       | Verdadero                 | Verdadero                                     |
| Caso 10        | DEU          | Menor  | Máster      | Falso                           | Verdadero                 | Verdadero                                     |

Estos casos de prueba aseguran que cada condición dentro de una decisión haya tenido el impacto necesario en el resultado final, alcanzando la cobertura MC/DC.

#9). Comentarios sobre los casos de prueba

## 1. Combinatoria total (420 casos)
**Descripción**: Cubre todas las combinaciones posibles de las variables de entrada (nacionalidad, certificación de inglés, edad, titulación).  
**Total de casos**: 420  
**Ventaja**: Garantiza una cobertura exhaustiva de todas las combinaciones.  
**Desventaja**: El número de pruebas es muy elevado, lo que puede ser ineficiente y costoso.

---

## 2. Each-Use (10 casos)
**Descripción**: Cubre al menos una vez cada valor posible de cada variable.  
**Total de casos**: 10  
**Ventaja**: Permite una cobertura básica de valores con un número reducido de pruebas.  
**Desventaja**: No cubre combinaciones o interacciones entre variables.

---

## 3. Pairwise (10 casos)
**Descripción**: Cubre todas las combinaciones posibles de pares de valores entre las variables relevantes (nacionalidad, certificación de inglés, edad, titulación).  
**Total de casos**: 10  
**Ventaja**: Genera el mínimo número de casos necesarios para cubrir todas las combinaciones de pares, garantizando eficiencia sin perder cobertura importante.  
**Desventaja**: No cubre combinaciones de tres o más variables a la vez.

---

## Conclusión sobre la cobertura:
- **Each-Use** es útil para asegurar que todos los valores de las variables se prueben, pero no cubre las interacciones entre ellas.
- **Pairwise** proporciona una cobertura eficiente al cubrir todas las combinaciones de pares, logrando un equilibrio entre exhaustividad y eficiencia.
- **Combinatoria total** es la más exhaustiva, pero el número de pruebas es elevado y poco práctico.

En resumen, **Pairwise** ofrece la mejor relación entre cobertura y eficiencia, mientras que **Each-Use** es adecuado para pruebas básicas de valores, y la **Combinatoria total** es solo útil en casos donde es fundamental cubrir todas las combinaciones posibles.

