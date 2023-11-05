## 1. Herramientas utilizadas 

**1.1. Monkey-cypress** 

**1.2. RIPuppet**

## 2. Descripción de los resultados 

Se ejecutaron pruebas automatizadas utilizando Monkey-Cypress y RIPuppet para la aplicación Web Ghost, con el objetivo de validar funcionalidad y encontrar errores poco comunes en el sistema. 

### **2.1. Pruebas aleatorias de reconocimiento tipo "Monkey"**

Ambientes de ejecución y características técnicas:

|       Herramienta  |      Aplicación bajo prueba  |           Dominio      |
|--------------------|:----------------------------:|:----------------------:|
|      Monkey        |     Ghost                    |     ghost/#/dashboard  |
|      Smart-monkey  |     Ghost                    |     ghost/#/dashboard  |

### **3. Resultados**
**3.1. Monkeys**

|       Prueba         |                                                                                                                                                         Resultados                                                                                                                                                     |                   Estados               |
|----------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------:|
|      Monkey          |     Durante la ejecución y de acuerdo al log configurado, hubo muchos eventos inválidos o no completados, posiblemente debido al diseño y estado de la aplicación. Los parámetros de configuración para la cantidad de eventos y seed determinan los flujos y la duración de exploración de la prueba.                 |     Pruebas ejecutadas exitosamente.    |
|      Smart-monkey    |     Durante la ejecución y de acuerdo al log configurado, hubo muchos eventos inválidos o no completados, posiblemente debido al diseño y estado de la aplicación. Distribuir los eventos de una forma u otra nos permite obtener una mayor interacción del monkey con el sistema y tener mayor cobertura de pruebas.  |     Pruebas ejecutadas exitosamente.    |

Durante la ejecución de los dos tipos de pruebas, se hicieron correcciones en el código fuente del “monkey” y de la aplicación bajo pruebas para poder generar resultados más significativos. **Sin embargo, estas situaciones podrían representar consumo de horas/hombres en tareas no contempladas en las estrategias de pruebas.**

**3.2. Ripper**

### **4. Evidencias**

Colocar videos

### **5. Pros y contras de las herramientas**

### **5.1. Monkey-Cypress**
### Pros:
* Al estar integrado con Cypress se facilita su ejecución por la facilidad de uso y sintaxis sencilla. 

* La herramienta puede explorar diferentes partes de la aplicación, lo que ayuda a descubrir problemas en partes que pueden haber sido omitidas fácilmente. 

### Contras:

* Dependiendo de la página donde se utiliza el monkey puede llegar a fallar por ciertas configuraciones como el tipo de scroll que maneje la página. 

* Puede consumir recursos tecnológicos (por ejemplo, horas/maquinas en un proveedor de nube) y generar poco valor a los interesados si los parámetros de configuración prolongan el tiempo de ejecución de los “monkeys”. 

* Pocos fiables y dependientes: pueden generar falsos positivos y ser altamente dependientes de un grupo de estados de los elementos UI de una aplicación, lo que significa que su código debe ser modificado constantemente.

### **5.2 RIPuppet**

### Pros: 

* Permite un control más detallado sobre el navegador, lo que resulta útil para simular escenarios complejos de usuario. 

### Contras: 

* La herramienta puede requerir servidores potentes para ejecutar pruebas exploratorias a gran escala ya que el consumo de recursos a medida que va aumentando su tamaño es considerable. 