# Kraken 
## Pros
- Como lenguaje de especificación y en combinación con los patrones GivenWhenThen, ayuda en la compresión de los requerimientos funcionales entre los diferentes miembros del equipo para garantizar la calidad del producto.
- Se puede utilizar su funcionalidad de Scenarios Outlines para generar escenarios de validación de datos.
- Se puede personalizar la toma de screenshots para poder ser usados si es necesarios (por ejemplo en VRT).

## Contras

- Puede ser difícil desarrollar escenarios de pruebas complicados (con multiples tipos de casos de pruebas) debido a la poca documentación del mismo así como de las diferentes herramientas que usan internamente (mocha, chai, webdriverio, cucumber, etc).

- Poca flexibilidad en la comunicación entre las plantillas semánticas de los pasos y sus correspondientes flujos lógicos (por ejemplo paso de parámetros muy básico)

- Documentación pobre, lo que hace que tome tiempo de investigación para poder implementar patrones (por ejemplo POM).

- Puede consumir tiempo y recursos de máquina para grandes cantidades de escenarios de pruebas en paralelo.

- No soporta todas las funcionalidades de cucumber (tales como Background o But)

# Playwright
## Pros
- Lenguaje altamente compatible y escrito en javascript.
- API para la captura de imagenes, haciendolo ideal para pruebas de regresión visual.
## Contras
- Puede ser temperalmental y/o arrojar flaky tests en cierto tipo de aplicaciones.

