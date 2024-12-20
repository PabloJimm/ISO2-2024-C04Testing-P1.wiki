# Informe: Selección de casos de prueba y solución de errores para la clase `App`

## 1. Selección de casos de prueba

La estrategia para la selección de los casos de prueba en la clase `App` se basó en los siguientes criterios:

- **Cobertura de escenarios de entrada**: Asegurarse de que la entrada del usuario se maneje correctamente en una variedad de situaciones, incluyendo entradas válidas y no válidas.
- **Casos límite y valores extremos**:
  - **Fechas de nacimiento**: Verificar la correcta identificación de la mayoría de edad con fechas exactas en los límites (por ejemplo, nacimiento el mismo día, justo en el límite de los 18 años).
  - **Valores de nacionalidad**: Comprobar tanto valores válidos de nacionalidad como valores fuera de los rangos permitidos para asegurar que la validación de la nacionalidad sea correcta.
  - **Certificación de inglés**: Ingresar valores válidos e inválidos para la certificación de inglés para garantizar que solo se acepten las opciones válidas (NULO, A1, A2, B1, B2, C1, C2).
  - **Números de teléfono válidos e inválidos**: Ingresar números con diferentes longitudes y formatos para asegurar que solo se acepten números enteros válidos.
  
- **Errores de entrada del usuario**: Realizar pruebas que simulen entradas inválidas para cada uno de los campos (por ejemplo, texto donde se espera un número, una fecha mal formateada, una nacionalidad inexistente, etc.).

## 2. Casos de prueba realizados

Los casos de prueba se agruparon en:

### Pruebas unitarias de métodos individuales:

- **Prueba de mayor de edad**: Verificar que el método `esMayorDeEdad()` retorna el valor correcto cuando el usuario tiene exactamente 18 años y cuando es menor o mayor de edad. Esto se evalúa proporcionando fechas de nacimiento correspondientes a estas situaciones.
  
- **Prueba de nacionalidad europea**: Asegurarse de que el método `esEuropea()` funcione correctamente cuando la nacionalidad ingresada es válida (en el conjunto de países europeos permitidos) y cuando no lo es.

- **Prueba de certificación de inglés**: Verificar que el método de validación de la certificación de inglés acepta solo valores válidos y rechaza los inválidos, como "NULO", "A1", "B2", y valores fuera de los esperados, como "A3".

- **Prueba de número de teléfono válido**: Comprobar que el número de teléfono ingresado sea procesado correctamente, asegurándose de que solo se acepten números enteros válidos y que se manejen correctamente los errores de formato.

### Pruebas funcionales del `main`:

- **Lógica completa de entrada y salida**: Asegurarse de que la clase `App` interactúe correctamente con el usuario para recibir los datos de entrada, procesarlos y mostrar la salida correspondiente. Esto incluye verificar:
  - Si las preguntas se muestran correctamente.
  - Si los valores de entrada son procesados correctamente.
  - Si la salida de la consola es la esperada en diferentes combinaciones de entrada.
  
- **Manejo de entradas inválidas**: Verificar que el sistema sea robusto ante entradas incorrectas. Esto incluye:
  - Fecha de nacimiento con formato incorrecto.
  - Nacionalidad no válida.
  - Certificación de inglés inválida.
  - Números de teléfono con caracteres no numéricos.

## 3. Tipos de pruebas realizadas

Las pruebas se realizaron en dos grandes categorías: 

1. **Pruebas unitarias**: Enfocadas en probar métodos individuales de la clase `Persona` que se usan en `App`, tales como:
   - **Mayoría de edad**: Verificar que la lógica para determinar si una persona es mayor de edad funciona correctamente con las fechas de nacimiento.
   - **Nacionalidad Europea**: Asegurar que los países válidos para la comprobación de nacionalidad sean correctamente reconocidos por el método `esEuropea()`.
   - **Certificación de inglés**: Evaluar que el método para verificar la certificación de inglés maneje correctamente los niveles válidos e inválidos.
   - **Teléfonos válidos**: Probar que el teléfono ingresado por el usuario sea un número válido.

2. **Pruebas funcionales del `main`**: Verificar que el flujo completo de la aplicación se ejecute correctamente, desde la entrada de los datos por parte del usuario hasta la salida esperada en la consola:
   - **Pruebas de flujo completo**: Asegurarse de que el usuario sea correctamente solicitado para cada entrada y que las respuestas se procesen como se espera, cubriendo todos los posibles escenarios de entrada y salida.

## 4. Resultados esperados

- **Fechas de nacimiento**: El sistema debe identificar correctamente si la persona es mayor de edad o no, tanto en el caso exacto de los 18 años como con fechas de nacimiento antes o después de esa fecha.
- **Nacionalidad**: El sistema debe aceptar solo nacionalidades válidas y rechazar las no válidas, devolviendo la respuesta correcta en cada caso.
- **Certificación de inglés**: El sistema debe aceptar solo los valores válidos para la certificación de inglés y rechazar cualquier valor no permitido.
- **Números de teléfono**: El sistema debe validar que el número de teléfono es un valor numérico y mostrar un error si se ingresa algo no numérico.

## 5. Capturas
  ### 5.1 Captura JaCoCo
![jacoco](https://github.com/user-attachments/assets/d8a155b8-6908-4526-8740-0416cd30b5e2)

  ### 5.2 Captura JUNit
![JUnit](https://github.com/user-attachments/assets/11d158a9-ab31-445a-8390-ab51464298d6)

  ### 5.3 Captura Surefire
![Surefire](https://github.com/user-attachments/assets/1761f8b2-083c-4229-aab6-d10a72c2c6dc)


## 6. Conclusión

La cobertura de pruebas incluye todos los casos posibles para la entrada de datos y la validación de la lógica en la clase `App`. El uso de pruebas unitarias y funcionales asegura que la clase maneje correctamente tanto las entradas válidas como las inválidas y que se obtenga la salida esperada en todos los casos. La estrategia de pruebas está orientada a garantizar que la clase funcione correctamente en una amplia variedad de situaciones, cubriendo tanto los casos típicos como los casos extremos.
