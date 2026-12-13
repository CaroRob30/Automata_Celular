# Autómata celular

Simulación por ciclos de plantas y animales sobre un tablero. Las entidades ocupan celdas y siguen reglas de movimiento, alimentación y reproducción. El programa registra eventos y movimientos para exportarlos a CSV.

## Ejecución local

Abre el proyecto con JDK 21 y ejecuta [Main](src/Main.java). En [Configuracion.java](src/AutomataCelular/Configuracion.java) se ajustan el tablero, la población y el número de ciclos. Para que la exportación funcione en otra máquina, configura `RUTA_DE_ARCHIVO` con una carpeta local con permisos de escritura.
