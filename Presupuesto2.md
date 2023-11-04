# Estrategia de Pruebas Presupuesto 2
# [Vídeo presentación](https://drive.google.com/file/d/1JBH1XHxL8QosqcdfJKKz78K8gAOTOl4U/view?usp=sharing)
---
## Aplicación Bajo Pruebas

### Nombre Aplicación
Ghost.

### Versión
5.69.0 

### Descripción  
Ghost es una aplicación poderosa para que los editores profesionales creen, compartan y hagan crecer un negocio en torno a su contenido. Viene con herramientas modernas para crear un sitio web, publicar contenido, enviar boletines y ofrecer suscripciones pagas a los miembros.

## Funcionalidades Core
- Inicio de sesión
- Recuperación de contraseña
- Registrarse
- Ver perfil de usuario
- Editar perfil de usuario
- Crear / agregar un nuevo miembro
- Editar / modificar un miembro existente
- Listar y filtrar miembros
- Crear / agregar un nuevo post
- Editar / modificar un post existente
- Programar publicación de posts
- Modificar posts publicados
- Listar y filtrar posts
- Crear / agregar una nueva página
- Editar / modificar una página existente
- Navegación de página
- Visualizar tablero de métricas
- Explorar contenido
- Crear / agregar un nuevo tag
- Editar / modificar un post existente
- Personalizar diseño y marca
- Personalizar página de inicio

### Diagrama de Arquitectura
Ghost es una aplicación web moderna y desacoplada con una arquitectura sensata basada en servicios.

<img width="750" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142438341/9ccf61a3-231f-4ae9-84dc-87239497972e">

### Front-end
- Una API JSON Core robusto
- Un hermoso cliente web admin
- Una cliente web frontend simple y poderosa

### Back-end
- En la capa de datos tenemos Bookshelf que es un ORM de JavaScript para Node.js, basado en el generador de consultas SQL de Knex
- También tenemos adaptadores de almacenamiento personalizados para hacer que su sistema de archivos sea completamente externo

## Diagrama de Contexto
Hay cinco roles diferentes de usuario del personal dentro de Ghost:

- Colaboradores (Collaborators): Puede iniciar sesión y escribir publicaciones, pero no puede publicar
- Autores (Autors): Puede crear y publicar nuevas publicaciones y etiquetas
- Editores (Editors): Puede invitar, administrar y editar autores y colaboradores
- Administradores (Administrators): Tener permisos completos para editar todos los datos y configuraciones
- Dueño (Owners): Un administrador que no se puede eliminar y tiene acceso a los detalles de facturación
- También se espera que pueda haber integraciones con otros componentes como ERP entre otros

<img width="750" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142438341/c105b48c-858b-4183-bbb3-cb0deb493683">

### Modelo de Datos
[Modelo de dominio](ModeloDominio)

### Modelo de GUI
[Modelo GUI desktop](https://uniandes-my.sharepoint.com/:u:/g/personal/cc_pinzonh1_uniandes_edu_co/Ecq_N_goeCBAihREoQSjdoEB2g43FRCajHrVNYwXy2_ZhQ?e=8DGonO)

[Modelo GUI móvil](https://uniandes-my.sharepoint.com/:u:/g/personal/cc_pinzonh1_uniandes_edu_co/EXNIqNoxzu1LslfZU8FZD4cB_LCh9JYVTsnrGIMtCssVNg?e=auGXnf)

# Contexto de la estrategia de pruebas
## Objetivos
### Objetivo general
Generar banco de conocimiento y bitácora de defectos funcionales de la versión actual y las versiones a desarrollar del producto a través de pruebas exploratorias continuas manuales.

### Objetivo específico
Mejorar la experiencia de usuario y las características funcionales del producto al detectar y corregir defectos.

## Duración de la iteración de pruebas
4 semanas, 7 horas laborales por día.

## Presupuesto de pruebas:
$500 USD

### Recursos Humanos
Se cuenta con un ingeniero automatizador junior con 30 horas de disponibilidad para el proceso de pruebas, el ingeniero cuenta con experiencia previa en pruebas manuales.

### Recursos Computacionales
Se disponen de 400 horas/máquina en Amazon AWS para ejecución de pruebas, distribuidas en 2 máquinas m6idn.4xlarge que cuenta con 16 núcleos, 64 GB de memoria RAM, un disco SSD de 950 GB y un ancho de banda de 50000Mbs con un costo de $1.273 USD la hora, para un total de $510 USD (2’101.200COP) en recursos computacionales usando Amazon EC2 ([Amazon m6i server instances](https://aws.amazon.com/ec2/instance-types/m6i/)).

<img width="1134" alt="Captura de pantalla 2023-10-29 a la(s) 13 40 34" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142438341/2a73faee-be95-46c7-b7a5-07f59a29f308">

### Recursos Económicos para la contratación de servicios/personal
Se cuenta con un presupuesto de $500 USD destinado a la contratación de servicios de outsourcing para pruebas.

Se contratará dos ingenieros de QA (Software QA):

- Senior Software QA Consultant Tester experto en pruebas manuales (Funcionales, Exploratorias, Humo, Regresión, Documentación de pruebas y reporte de errores):
    * Tiempo de contratación: 4 semanas
    * Costo total: $200USD ~ $830.988COP
    * [Perfil](https://www.fiverr.com/s/YPbprp)

- Software Tester and Quality Assurance Engineer experto en automatización web y preparación en documentación de projecto:
    * Tiempo de contratación: 4 semanas
    * Costo: Paquete PREMIUM 30 horas por semana $60USD ~ $249.296,4COP
    * Costo total: 240USD ~$1'000.000 COP
    * [Perfil](https://www.fiverr.com/s/9xKmGE)

Los costos fueron calculados con la conversión actual de moneda a la hora de crear los detalles del documento:

<img width="482" alt="Captura de pantalla 2023-10-29 a la(s) 14 13 01" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142438341/cb883e88-dab0-4a47-9fbf-3e4790d37f41">

Cotización del dólar en Colombia. Tomada de Dólar TRM Hoy en Colombia [(dolar-colombia.com)](https://www.dolar-colombia.com/2023-10-27)

Basado en la información provista por Computrabajo, se estima el costo del profesional de la siguiente manera:

<img width="375" alt="Captura de Pantalla 2023-11-03 a la(s) 8 41 05 p m" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142068448/5acf057e-dfd7-4b24-8ceb-7bf5db0bb221">



|  Descripción                       | Costo por hora  | Costo por 30 horas   |
|------------------------------------|---------------- |----------------------|
|  Automatizador junior              | 12.380 COP      | 371,400 COP          |
|  **Total**                         | 12.380 COP      | **371,400 COP**      |



## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Sistema | Funcionales | Automatización | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Funcionales | Manual | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Caja negra | Automatización | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Caja negra | Manual | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Positivo y negativo | Automatización | Garantizar todas las respuestas funcionales positivas y negativas del producto. |
| Sistema | Positivo y negativo | Manual | Garantizar todas las respuestas funcionales positivas y negativas del producto. |
| Sistema | Record & Replay | Automatización | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Caja negra | Automáticas | Monkeys: Encontrar casos extremos en los flujos de la aplicación.
| Sistema | Caja negra | Automáticas | Ripper: Encontrar y dejar en evidencia flujos alternativos de la aplicación. Aumento de la cobertura de pruebas.



## Distribución de Esfuerzo
* Se propone distribuir el esfuerzo en 20% pruebas manuales y 80% en pruebas automatizadas y en pruebas automáticas en combinación con herramientas de integración y despliegue continuo. Esto con el fin de seguir los conceptos de la pirámide de automatización.

<img width="395" alt="image" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142267769/5e14ef3e-d3ff-4366-81ef-3c87b64b3555">


* Se recomienda enfoque en método de pruebas continuas.

* Para cada profesional de QA outsourcing se sugiere la siguiente distribución en horas por día:

Actividad | Horas
-- | --
Pruebas exploratorias manuales | 1.5
Configuración y ejecución de pruebas automáticas. Monkeys y Rippers | 3.5
Documentación de evidencias y resultados | 2

Para el profesional de QA se sugiere implementar la siguiente distribución por día en la última iteración:

Actividad | Horas
-- | --
Pruebas exploratorias manuales | 4
Documentación de evidencias y resultados | 2

Con respecto a la distribución de horas/máquina, cada ingeniero tiene hasta 4 horas diarias por iteración para el uso de las maquinas en pruebas exploratorias manuales.

Con respecto a la distribución de horas/máquina, las pruebas automáticas podrán usar hasta 16 horas diarias por iteración de la quota total del tiempo disponible.


### Distribución en formato excel.
**MISING**

### Distribución en formato Gantt o Roadmap.
**MISING**

### Distribución en texto.

### Iteración #1
Configuración de herramientas para el agilismo. 

Pruebas exploratorias manuales y automatizadas sobre las siguientes funcionalidades y documentación de pruebas y errores:

- Inicio de sesión
- Recuperación de contraseña
- Registrarse
- Ver perfil de usuario
- Editar perfil de usuario
- Crear nuevo miembro

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+1)

### Iteración #2
Pruebas exploratorias manuales y automatizadas sobre las siguientes funcionalidades y documentación de pruebas y errores:

- Editar miembro existente
- Listar y filtrar miembros
- Crear nuevo post
- Editar un post existente
- Modificar un post existente
- Programar publicación de posts

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+2)

### Iteración #3
Pruebas exploratorias manuales y automatizadas sobre las siguientes funcionalidades y documentación de pruebas y errores: 

- Modificar posts publicados
- Listar posts
- Filtrar posts
- Crear una nueva página
- Editar una página existente
- Navegación de página

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+3)

### Iteración #4
Pruebas exploratorias manuales y automatizadas sobre las siguientes	funcionalidades y documentación de pruebas y errores:

- Visualizar tablero de métricas
- Explorar contenido
- Crear un nuevo tag
- Editar un post existente
- Personalizar diseño y marca
- Personalizar página de inicio

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+4)