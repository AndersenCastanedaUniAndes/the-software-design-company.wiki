## Herramientas utilizadas
* Monkey-cypress
* RIPuppet 

## Resultados de las pruebas aleatorias

### Descripción técnica
| Prueba | Aplicación bajo prueba | Dominio
| -- | -- | -- |
| Monkey | Ghost | ghost/#/dashboard |
| Smart-monkey | Ghost | ghost/#/dashboard |

### Resultados
| Prueba | Resultados | Estados|
|-- | -- | --|
| Monkey | Durante la ejecución y de acuerdo al log configurado, hubo muchos eventos inválidos o no completados, posiblemente debido al diseño y estado de la aplicación. Los parámetros de configuración para la cantidad de eventos y seed determinan los flujos y la duración de exploración de la prueba. | Pruebas ejecutadas exitosamente.
Smart-monkey | Durante la ejecución y de acuerdo al log configurado, hubo muchos eventos inválidos o no completados, posiblemente debido al diseño y estado de la aplicación. Distribuir los eventos de una forma u otra nos permite obtener una mayor interacción del monkey con el sistema y tener mayor cobertura de pruebas. | Pruebas ejecutadas exitosamente.|

Durante la ejecución de los dos tipos de pruebas, se hicieron correcciones en el código fuente del “monkey” y de la aplicación bajo pruebas para poder generar resultados más significativos. Sin embargo, estas situaciones podrían representar consumo de horas/hombres en tareas no contempladas en las estrategias de pruebas.

### Evidencias 

_Colocar videos aqui..._

### Ventajas y desventajas






