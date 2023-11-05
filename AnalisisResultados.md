## 1. Herramientas utilizadas 

**1.1 Monkey-cypress** 
* [Código fuente Monkey-Cypress](https://github.com/AndersenCastanedaUniAndes/the-software-design-company/tree/main/Entrega-semana-4/monkeys)

**1.2 RIPuppet**
* [Código fuente RIPuppet](https://github.com/AndersenCastanedaUniAndes/the-software-design-company/tree/main/Entrega-semana-4/rippers)

## 2. Descripción de los resultados 

Se ejecutaron pruebas automatizadas utilizando Monkey-Cypress y RIPuppet para la aplicación Web Ghost, con el objetivo de validar funcionalidad y encontrar errores poco comunes en el sistema. 

### **2.1 Pruebas aleatorias de reconocimiento tipo "Monkey"**

Ambientes de ejecución y características técnicas:

|       Herramienta  |      Aplicación bajo prueba  |           Dominio      |
|--------------------|:----------------------------:|:----------------------:|
|      Monkey        |     Ghost                    |     ghost/#/dashboard  |
|      Smart-monkey  |     Ghost                    |     ghost/#/dashboard  |

### **2.2 Pruebas de exploración sistemáticas tipo "Ripping"**

|       Herramienta  |      Aplicación bajo prueba  |      Nodo Inicio      | Niveles de profundidad |
|--------------------|----------------------------  |-----------------------|-----|
|      RIPupet       |     Ghost                    |     ghost#/signin     |   3 |


### **2.3 Resultados**
#### **Monkeys**

|       Prueba         |                                                                                                                                                         Resultados                                                                                                                                                     |                   Estados               |
|----------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------:|
|      Monkey          | Durante la ejecución y de acuerdo al log configurado, hubo muchos eventos inválidos o no completados, posiblemente debido al diseño y estado de la aplicación. | Pruebas ejecutadas exitosamente. |
|| Los parámetros de configuración para la cantidad de eventos y seed determinan los flujos y la duración de exploración de la prueba.                 |     Pruebas ejecutadas exitosamente.    |
|      Smart-monkey    | Durante la ejecución y de acuerdo al log configurado, hubo muchos eventos inválidos o no completados, posiblemente debido al diseño y estado de la aplicación. | Pruebas ejecutadas exitosamente. |
|| Distribuir los eventos de una forma u otra nos permite obtener una mayor interacción del monkey con el sistema y tener mayor cobertura de pruebas.  |     Pruebas ejecutadas exitosamente.    |

Durante la ejecución de los dos tipos de pruebas, se hicieron correcciones en el código fuente del “monkey” y de la aplicación bajo pruebas para poder generar resultados más significativos. **Sin embargo, estas situaciones podrían representar consumo de horas/hombres en tareas no contempladas en las estrategias de pruebas.**

#### **Rippers**
|       Prueba         |     Resultados       | Estados |
|----------------------|:--------------------:|:---------------------------------------:|
|      Ripper          | Durante la ejecución con 3 niveles de profundidad y la heurística configurada, el algoritmo logró identificar y explorar 49 nodos de navegación. | Prueba ejecutadas exitosamente. |
| | Durante la ejecución, la exploración se fue a otras páginas dado que Ghost tiene links internos hacia lo cual incremento el tiempo de exploración y el grafo de información generado.      |     Prueba ejecutadas exitosamente.    |


El uso de rippers puede generar resultados más significativos con menos falsos positivos en la exploración de aplicaciones en comparación con los "monkeys". La generación de los resultados generados combinado con una buena herramienta de visualización puede facilitar la interpretación de ellos así como la identificación y documentación de defectos ("bugs").


### **2.3 Evidencias**
**Monkeys**
- [monkey (sin heuristicas)](
https://jam.dev/c/85707f21-4bb2-49d5-98a7-14a416248412)
- [monkey "smart" (con heuristicas)](https://jam.dev/c/f7e603b9-98b3-460c-8642-c969b201d425)

**Rippers**
 - [Evidencia de ejecución  y resultados](https://uniandes-my.sharepoint.com/:v:/g/personal/cc_pinzonh1_uniandes_edu_co/EVhFK3TMuPtBn0ohoC830RgB7s6ToCiRAEPkzcQoKzKYLQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=TOwD71)


### **2.4 Ventajas**
#### **Monkeys**
* La ejecución, uso y curva de aprendizaje es relativamente sencillo al estar soportado por Cypress.

* La herramienta puede explorar diferentes secciones de la aplicación, lo que ayuda a descubrir casos extremos en partes que pueden haber sido omitidas fácilmente. 

#### **Rippers**
* Permite un control más detallado sobre el navegador, lo que resulta útil para simular escenarios complejos de usuario.
* El reporte de errores es más detallado el cual genera un grafo de los estados visitados en la ejecución al igual que indica con claridad el error que se genera.  
* Permite tener un histórico de las ejecuciones realizadas. 

### **2.5 Desventajas**
#### **Monkeys**
* Dependiendo de la página donde se utiliza el monkey puede llegar a fallar por ciertas configuraciones como el tipo de scroll que maneje la página. 

* Puede consumir recursos tecnológicos (por ejemplo, horas/maquinas en un proveedor de nube) y generar poco valor a los interesados si los parámetros de configuración prolongan el tiempo de ejecución de los “monkeys”. 

* Pocos fiables y dependientes: pueden generar falsos positivos y ser altamente dependientes de un grupo de estados de los elementos UI de una aplicación, lo que significa que su código debe ser modificado constantemente. 

#### **Rippers**
* La herramienta puede requerir servidores potentes para ejecutar pruebas exploratorias a gran escala ya que el consumo de recursos a medida que va aumentando su tamaño es considerable. 
* La ejecución toma más tiempo que con pruebas aleatorias por la construcción de memoria de eventos y el uso de la heurística. 
* Si se realiza alguna configuración inadecuada, no se puede saber en qué momento de la ejecución fallo. 
* Se requiere una buena configuración de la maquina a nivel de RAM para poder ejecutar las pruebas sin problemas lo cual puede generar incrementos en los presupuestos establecidos.

### Errores encontrados 
Los errores pueden ser encontrados en el sistema de reporte de incidencias.
* https://github.com/AndersenCastanedaUniAndes/the-software-design-company/issues/36
* https://github.com/AndersenCastanedaUniAndes/the-software-design-company/issues/37
* https://github.com/AndersenCastanedaUniAndes/the-software-design-company/issues/38