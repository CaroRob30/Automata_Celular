# Autómata celular

Simulación de un ecosistema en Java. Plantas y animales ocupan celdas de un tablero y evolucionan durante varios ciclos según reglas de movimiento, alimentación, convivencia y reproducción.

## Qué muestra

- Modelado orientado a objetos de seres vivos y celdas.
- Reglas de comportamiento organizadas por responsabilidad.
- Registro de eventos y movimientos con exportación a CSV.

## Ejecutar

Abre el proyecto con **JDK 21** y ejecuta [`Main`](src/Main.java). Los parámetros del tablero, los ciclos y la población inicial están en [`Configuracion.java`](src/AutomataCelular/Configuracion.java). Para exportar los CSV en otra máquina, configura `RUTA_DE_ARCHIVO` con una carpeta local que tenga permisos de escritura.
