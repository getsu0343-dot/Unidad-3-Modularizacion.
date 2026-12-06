# Unidad-3-Modularizacion.
## Datos Generales
* **Materia:** Lenguajes de Interfaz
* **Unidad:** 3 - Modularización de Ensamblador
* **Alumno:** Alexis Serrano Salomon
* **Horario:** 10:00 - 11:00
* **Docente:** José Luis Medina Jiménez

---

## Índice de Prácticas

1. **[Práctica 1: Manejo de cadena vacía (`CadenaV.asm`)](CadenaV.asm)**
   * **¿Qué hace?** Solicita una cadena de texto al usuario (hasta 100 caracteres) y delega el conteo de longitud al procedimiento `ContarCaracteres` recorriendo la memoria hasta encontrar el carácter nulo (`0`). Si el usuario presiona *Enter* sin escribir nada (longitud `0`), muestra un mensaje de error y vuelve a pedir el texto; de lo contrario, imprime el total de caracteres y la cadena almacenada.
   * <img width="367" height="388" alt="image" src="https://github.com/user-attachments/assets/2827795d-a464-4e8c-a0a8-acb2d463d0c5" />


2. **[Práctica 2: Uso de Macros (`Macros.asm`)](Macros.asm)**
   * **¿Qué hace?** Demuestra las ventajas de la modularización mediante macros comparando dos formas de imprimir mensajes en pantalla: utilizando una macro personalizada (`ImprimirTexto`) que encapsula la carga de dirección (`OFFSET`), `WriteString` y el salto de línea (`Crlf`), frente a escribir esas mismas instrucciones de forma repetitiva y manual.
   * <img width="886" height="578" alt="image" src="https://github.com/user-attachments/assets/e90c12eb-1bf6-42c9-934b-fb07af7f47bd" />


3. **[Práctica 3: Manejo de pila manual (`PilaM.asm`)](PilaM.asm)**
   * **¿Qué hace?** Calcula el área de un rectángulo (`base * altura`) pasando los parámetros manualmente a través de la pila (`PUSH`) hacia el procedimiento `ObtenerArea`, el cual accede a ellos creando su propio marco de pila (`EBP`) y limpia los argumentos al retornar mediante `RET 8`. Además, verifica al finalizar que el puntero de pila (`ESP`) quede equilibrado y que el registro `EBX` conserve su valor original intacto.
   * <img width="938" height="692" alt="image" src="https://github.com/user-attachments/assets/fffa04f2-324c-4a2b-ac1e-dd15147b6d74" />


4. **[Práctica 4: Procedimientos anidados (`ProcedimientosAnidados.asm`)](ProcedimientosAnidados.asm)**
   * **¿Qué hace?** Ilustra el flujo de ejecución y el apilamiento de direcciones de retorno en llamadas encadenadas: `main` invoca a `ImprimirInforme`, este a `ImprimirTitulo` y este último a `ImprimirLinea`. Cada nivel imprime mensajes de entrada (`-->`) y salida (`<--`) junto con partes de un reporte, evidenciando el comportamiento LIFO (*Last-In, First-Out*) de la pila del procesador.
   * <img width="923" height="701" alt="image" src="https://github.com/user-attachments/assets/0f192f84-9e29-4e90-a759-60bb0f03519f" />

