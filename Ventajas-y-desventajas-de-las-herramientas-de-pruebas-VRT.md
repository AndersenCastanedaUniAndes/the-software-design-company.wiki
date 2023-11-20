## ResembleJS
### Ventajas
- Facilidad para integrar otras librerías al igual que ligera y fácil de integrar con herramientas de E2E.
- Altamente configurable con respecto al análisis de imágenes y umbrales de error.
- Ofrece una API sencilla para comparar imágenes y obtener detalles sobre las diferencias.
### Desventajas
- No posee una generación de reportes por lo cual se debe hacer un esfuerzo para generar reportes personalizados y utilizar de manera eficiente los resultados que comparte.
- Si no se realiza una configuración adecuada puede generar problemas en los resultados al momento de comparar las imágenes de pruebas con las imágenes de referencia.
- Se enfoca principalmente en la comparación de imágenes y no ofrece funcionalidades para pruebas más amplias.
- No es totalmente independiente. Es necesaria la intervención humana para poder interpretar los resultados y determinar si existen regresiones o no.
- Ejecutar pruebas de regresión visual sobre dos tipos de versiones diferentes (tipo "breaking changes") de la misma app, puede conllevar muchas horas/hombres y horas/maquinas para poder diseñar, implementar y ejecutar las pruebas e2e para regresiones visuales.

## BackstopJS
### Ventajas
- Generación de reporte automático.
- Facilidad para integrar otras librerías al igual que ligera y fácil de integrar con herramientas de E2E.


### Desventajas
- Se requiere hacer demasiados pasos para poder comparar solo imágenes ya que la herramienta se encarga de correr las pruebas automáticamente y tomar los screenshots de referencia.
- Al ser una herramienta más completa y generar reportes automáticamente, puede requerir más recursos computacionales y de almacenamiento para ejecutar pruebas.
- La curva de aprendizaje, puede llevar tiempo comprender completamente la configuración y la estructura de la herramienta.
- No es totalmente independiente. Es necesaria la intervención humana para poder interpretar los resultados y determinar si existen regresiones o no.
- Ejecutar pruebas de regresión visual sobre dos tipos de versiones diferentes (tipo "breaking changes") de la misma app, puede conllevar muchas horas/hombres y horas/maquinas para poder diseñar, implementar y ejecutar las pruebas e2e para regresiones visuales.

