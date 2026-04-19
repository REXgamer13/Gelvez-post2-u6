# Gelvez-post2-u6 - Refactor de Spaghetti Code con Strategy + Command

## Objetivo
Este proyecto muestra el paso de un procesamiento de pedidos con alta complejidad ciclomática y anidamiento profundo hacia una arquitectura mas mantenible usando patrones de diseno.

Se compara:
- **Antes**: logica concentrada y anidada en `ProcesadorPedidos`.
- **Despues**: logica separada por responsabilidades con `Strategy` y `Command`.

## Arquitectura aplicada
La solucion se organiza alrededor de dos patrones:

- **Strategy**: encapsula reglas de descuento por tipo de cliente.
- **Command**: encapsula la accion de procesar un pedido.

Flujo general:
1. `Main` crea la lista de pedidos.
2. `SelectorEstrategia` elige la estrategia segun el tipo de cliente.
3. Se crea `ComandoProcesarPedido` por cada pedido.
4. Se ejecuta `ComandoPedido.ejecutar()` para imprimir resultado y alertas.

## Descripcion de clases creadas

### Clases de dominio y entrada
- `Pedido`: entidad inmutable con `id`, `tipoCliente`, `total`, `codigoPromo`.
- `Main`: punto de entrada; construye pedidos de ejemplo y ejecuta comandos con stream.

### Clases del patron Strategy
- `EstrategiaDescuento`: interfaz con `calcular(Pedido)` y `getNombre()`.
- `DescuentoVIP`: reglas para VIP (tramos por total y promociones `VIPEXTRA` / prefijo `VIP`).
- `DescuentoPremium`: reglas para PREMIUM (`>500`, promo `PREM10`, base 10%).
- `DescuentoEstandar`: reglas para ESTANDAR (`FIRST*`, `SAVE5`, default bajo).
- `SelectorEstrategia`: mapa de estrategias y seleccion por `tipoCliente` con fallback a ESTANDAR.

### Clases del patron Command
- `ComandoPedido`: interfaz command con `ejecutar()`.
- `ComandoProcesarPedido`: command concreto que aplica estrategia, calcula total final y reporta alerta por alto valor.

### Clase de referencia del estado inicial (antes)
- `ProcesadorPedidos`: implementacion monolitica con condicionales anidados, descuentos y notificacion mezclados en un solo metodo.

## Comparacion del nivel de anidamiento (antes vs despues)

| Aspecto | Antes (`ProcesadorPedidos`) | Despues (Strategy + Command) |
|---|---|---|
| Punto de decision principal | Un metodo grande con multiples ramas | Decisiones distribuidas por estrategia |
| Profundidad maxima de anidamiento | ~6 niveles (comentado en el codigo) | 1-2 niveles por clase en promedio |
| Acoplamiento de responsabilidades | Calculo + impresion + alerta en el mismo bloque | Responsabilidades separadas por interfaz/clase |
| Escalabilidad de reglas | Agregar reglas aumenta `if/else` global | Se agrega o ajusta una estrategia puntual |
| Legibilidad | Baja en bloques largos | Alta por clases pequenas y enfocadas |

### Lectura rapida de mejora
- Se reduce anidamiento profundo en un unico metodo.
- Se elimina el `if/else` central para tipo de cliente reemplazandolo por polimorfismo.
- Cada regla de negocio queda localizada y testeable por separado.

## Como ejecutar el proyecto

### Requisitos
- Java **26** (el `pom.xml` usa `maven.compiler.source/target = 26`).
- Maven 3.9+.

### Compilar
```powershell
mvn -q -DskipTests compile
```

### Ejecutar
```powershell
java -cp target/classes com.universidad.antipatrones.Main
```

> Nota: si se usa una JVM menor (por ejemplo 25), puede aparecer `UnsupportedClassVersionError` por diferencia de version de bytecode.

## Captura de salida de la ejecucion
La evidencia de ejecucion se encuentra en la raiz del proyecto:

![Salida de ejecucion](EjecucionSalida.png)

## Estructura relevante

- `src/main/java/com/universidad/antipatrones/Main.java`
- `src/main/java/com/universidad/antipatrones/ProcesadorPedidos.java`
- `src/main/java/com/universidad/antipatrones/ComandoPedido.java`
- `src/main/java/com/universidad/antipatrones/ComandoProcesarPedido.java`
- `src/main/java/com/universidad/antipatrones/EstrategiaDescuento.java`
- `src/main/java/com/universidad/antipatrones/DescuentoVIP.java`
- `src/main/java/com/universidad/antipatrones/DescuentoPremium.java`
- `src/main/java/com/universidad/antipatrones/DescuentoEstandar.java`
- `src/main/java/com/universidad/antipatrones/SelectorEstrategia.java`
- `src/main/java/com/universidad/antipatrones/Pedido.java`

