# Estrategia de Pruebas Presupuesto 1
## [Vídeo presentación Falta Link]()
------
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
- Editar información de perfil de usuario (Password, info básica) 
- Búsqueda en aplicación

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
Incrementar el banco de conocimiento y bitácora de defectos funcionales de las nuevas versiones del producto a través de pruebas automatizadas en desarrollo con integración continua y pruebas exploratorias manuales sobre despliegues continuo de versiones.

### Objetivos específicos
- Garantizar características funcionales y no funcionales de unidades aisladas de software.
- Garantizar todas las respuestas funcionales positivas y negativas del producto.
- Validar el correcto funcionamiento de la aplicación.

## Duración de la iteración de pruebas
8 semanas, 8 horas laborales por semana.

## Presupuesto de pruebas:

### Recursos Humanos
El equipo de pruebas estará conformado por cuatro ingenieros automatizadores senior con experiencia previa en pruebas manuales y pruebas automatizadas, cada ingeniero dedicará 64 horas para el proceso de pruebas.

### Recursos Computacionales
El equipo de pruebas cuenta con su propio equipo de cómputo personal para el desarrollo de la estrategia de pruebas.

### Recursos Económicos para la contratación de servicios/personal
Basado en la información provista por Glassdoor, se estima los costos por hora de los profesionales de la siguiente manera:

<img width="494" alt="image" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142367201/b6f5fd41-05a3-4103-bf61-25de6c297de0">


|  Descripción                       | Costo por hora  | Costo por 50 horas   |
|------------------------------------|---------------- |----------------------|
|  Ingeniero automatizador Senior    | 86.080 COP      |5’509.120  COP        |
|  Ingeniero automatizador Senior    | 86.080 COP      |5’509.120  COP        |
|  Ingeniero automatizador Senior    | 86.080 COP      |5’509.120  COP        |
|  Ingeniero automatizador Senior    | 86.080 COP      |5’509.120  COP        |
|  **Total**                         | 344.320 COP     | **22’036.480  COP**  |


## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Sistema | Funcionales | Manual | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Caja negra | Manual | Garantizar todas las respuestas funcionales positivas y negativas del producto.  |
| Sistema | Positivo y negativo | Automatizadas| Encontrar defectos o “bugs” debido al despliegue de nuevas versiones de la aplicación.  |
| Sistema | Caja negra  | Automatizadas | Aumento de la cobertura de pruebas.                  |  
| Sistema | Caja negra  | Automáticas | Encontrar y dejar en evidencia flujos alternativos y casos extremos en los flujos de la aplicación.  |  


## Distribución de Esfuerzo
* Se propone distribuir el esfuerzo en 50% pruebas manuales y 50% en pruebas automatizadas en combinación con herramientas de integración y despliegue continuo con enfoque en método de pruebas continuas. Se propone el uso de pruebas automatizadas de integración y de sistemas (e2e, de reconocimiento, de regresión visual y técnicas de generación de datos.). Cada sub ítem de cada iteración tiene una intensidad de 2horas/persona. 

* Con respecto a la distribución de horas/máquina, cada ingeniero tiene hasta 10 horas diarias por iteración para el uso de las mismas. 
 
* Las estrategias de prueba usarán diferentes fuentes de datos para manejar los diferentes casos de éxito y falla para satisfacer las pruebas de aceptación, entre las fuentes de datos se usarán sistemas de generación de datos aleatorios y tablas de datos.

### Distribución en formato Gantt o Roadmap.
** (SE DEBE MODIFICAR) Tener en cuenta que la pestaña del tipo de vista en github debe estar en ROADMAP**
https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1

### Distribución en texto 

### Iteración #1
Pruebas exploratorias manuales y automatización de pruebas de extremo a extremo sobre las siguientes funcionalidades: 

- Filtro de miembros  

- Personalizar diseño y marca 

- Editar información de perfil de usuario 

Escenarios de validación de datos a-priori y automatización de pruebas de extremo a extremo sobre las siguientes funcionalidades: 

- Filtro de posts

Reporte de incidencias encontrado en las pruebas exploratorias y Escenarios de validación de datos a-priori.

[Planeación (CAMBIAR)](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+1)


**_Desde la semana 2 se procede a realizar pruebas de la aplicación Ghost para una vista en versión móvil._**

### Iteración #2
Pruebas de reconocimiento (Pruebas de exploración sistemática usando Rippers con un nivel de profundidad de 10 niveles) sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Crear un nuevo miembro 
- Editar miembro existente 
- Listar y filtrar miembros

Reporte de incidencias encontrado en las pruebas de reconocimiento

[Planeación CAMBIAR](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+2)

### Iteración #3
Pruebas de reconocimiento (Pruebas aleatorias usando Monkeys con semilla de generación diferente a la usada para la versión de escritorio) sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Crear nuevo post 
- Editar un post existente 
- Modificar un post existente 

Reporte de incidencias encontradas en las pruebas de reconocimiento. 

[Planeación CAMBIAR](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+3)

### Iteración #4
Pruebas E2E sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Programar publicación de posts 
- Modificar posts publicados 
- Listar posts

[Planeación CAMBIAR](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+4)

### Iteración #5
Pruebas E2E sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Personalizar diseño y marca 
- Personalizar página de inicio 

[Planeación CAMBIAR]()

### Iteración #6
Se realizan pruebas de regresión visual. Se debe hacer comparativa con la versión de Ghost 4.48.9 utilizando la herramienta BackstopJS sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Navegación de página 
- Visualizar tablero de métricas 
- Explorar contenido 

Reporte de incidencias encontradas en las pruebas de regresión visual. 

[Planeación CAMBIAR]()

### Iteración #7
Pruebas E2E con estrategias de validación de datos (Generación aleatoria, a-priori) sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Crear un nuevo tag 
- Editar un post existente 

Reporte de incidencias encontradas con la generación de datos aplicada a las pruebas realizadas a las funcionalidades. 

[Planeación CAMBIAR]()

### Iteración #8
Pruebas E2E con estrategias de validación de datos (A-priori, Pseudoaleatoria) sobre las siguientes funcionalidades en la versión móvil de la aplicación: 

- Filtrar posts 
- Crear una nueva página 
- Editar una página existente 

Reporte de incidencias encontradas con la generación de datos aplicada a las pruebas realizadas a las funcionalidades. 

[Planeación CAMBIAR]()