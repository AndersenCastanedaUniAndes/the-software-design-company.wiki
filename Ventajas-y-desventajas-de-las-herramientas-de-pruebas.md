## Cypress
### Ventajas
- El estilo para escribir las pruebas es muy intuitivo y fácil al estar basado en mocha, chai y javascript. La curva de aprendizaje es relativamente fácil si se tiene conocimiento en javascript puro.
- Facilidad para integrar herramientas externas para generación y visualización de resultados.
- Variedad de opciones para ejecución de pruebas.
- GUI para visualización y ejecución de pruebas muy intuitivas.

### Desventajas
- El uso del patrón GivenWhenThen puede generar grupo de pruebas anidadas largas.

## Kakren
### Ventajas
- Como lenguaje de especificación y en combinación con los patrones GivenWhenThen, ayuda en la compresión de los requerimientos funcionales entre los diferentes miembros del equipo para garantizar la calidad del producto.


### Desventajas
- Puede ser dificil desarrollar escenarios de pruebas complicados (con casos multiples tipos de casos de pruebas) debido a la poca documentación del mismo asi como de las diferentes herramientas que usan internamente (mocha, chai, webdriverio, cucumber, etc).

- Poca flexibilidad en la comunicación entre las plantillas semánticas de los pasos y sus correspondientes flujos lógicos (por ejemplo paso de parámetros muy básico)

- Documentación pobre.

- Puede consumir tiempo y recursos de máquina para grandes cantidades de escenarios de pruebas en paralelo (se desconoce si es posible ejecución serial de pruebas debido a la pobre documentación).
