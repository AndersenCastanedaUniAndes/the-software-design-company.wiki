# Estrategia de Pruebas Presupuesto 1
## [Vídeo presentación](https://drive.google.com/file/d/18cNwhcnrTJ5I490TEy4dHZByNAOjWqKO/view?usp=sharing)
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
Generar banco de conocimiento y bitácora de defectos funcionales de las nuevas versiones del producto a través de pruebas unitarias en desarrollo con integración continua y pruebas exploratorias manuales sobre despliegues continuo de versiones.

### Objetivos específicos
- Garantizar características funcionales y no funcionales de unidades aisladas de software.
- Garantizar todas las respuestas funcionales positivas y negativas del producto.
- Validar el correcto funcionamiento de la aplicación.

## Duración de la iteración de pruebas
4 semanas, 7 horas laborales por día.

## Presupuesto de pruebas:

### Recursos Humanos
El equipo de pruebas estará conformado por tres ingenieros automatizadores junior con experiencia previa en pruebas manuales y capacitación en pruebas automatizadas, cada ingeniero dedicará 50 horas para el proceso de pruebas.

### Recursos Computacionales
El equipo de pruebas cuenta con 200 horas máquina, distribuidas en 3 máquinas m6idn.4xlarge que cuenta con 16 núcleos, 64 GB de memoria RAM, un disco SSD de 950 GB y un ancho de banda de 50000Mbs con un costo de $1.273 USD la hora, para un total de $255 USD (1’072.000COP) en recursos computacionales usando Amazon EC2 ([Amazon m6i server instances](https://aws.amazon.com/ec2/instance-types/m6i/)).

<img width="1134" alt="Captura de pantalla 2023-10-29 a la(s) 13 40 34" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142438341/2a73faee-be95-46c7-b7a5-07f59a29f308">

### Recursos Económicos para la contratación de servicios/personal
Basado en la información provista por Computrabajo, se estima los costos por hora de los profesionales de la siguiente manera:

<img width="375" alt="Captura de Pantalla 2023-11-03 a la(s) 8 41 05 p m" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142068448/5acf057e-dfd7-4b24-8ceb-7bf5db0bb221">



|  Descripción                       | Costo por hora  | Costo por 50 horas   |
|------------------------------------|---------------- |----------------------|
|  Automatizador junior              | 12.380 COP      |619.000 COP           |
|  Automatizador junior              | 12.380 COP      |619.000 COP           |
|  Automatizador junior              | 12.380 COP      |619.000 COP           |
|  **Total**                         | 37.140 COP      | **1.857.000 COP**    |

Servicio / curso de capacitación para la calidad de software se describe de la siguiente manera:
[Curso](https://www.udemy.com/course/calidad-de-software/)

- 3.5 Horas por persona
- Plataforma: Udemy 
- Precio del curso: 49.900COP

<img width="863" alt="Captura de pantalla 2023-10-29 a la(s) 13 45 34" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142438341/3d9b98db-ec2f-407f-8958-76832d7e49ab">

## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Unitarias | Caja blanca | Automatización | Garantizar características funcionales y no funcionales de unidades aisladas de software. |
| Unitarias | Positivo y negativo | Automatización | Garantizar todas las respuestas funcionales positivas y negativas del producto. |
| Sistema | Funcionales | Manual | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Caja negra | Manual | Validar el correcto funcionamiento de la aplicación. |
| Sistema | Positivo y negativo | Manual | Garantizar todas las respuestas funcionales positivas y negativas del producto. |
| Sistema | Caja negra  | Automáticas | Monkeys: Encontrar casos extremos en los flujos de la aplicación.                  |  
| Sistema | Caja negra  | Automáticas | Ripper: Encontrar y dejar en evidencia flujos alternativos de la aplicación. Aumento de la cobertura  de pruebas.       |  

## Distribución de Esfuerzo
* Se propone distribuir el esfuerzo en 30% pruebas manuales y 70% en pruebas automatizadas y en pruebas automáticas en combinación con herramientas de integración y despliegue continuo. 

* Se recomienda enfoque en método de pruebas continuas. 

* Para cada profesional de QA se sugiere la siguiente distribución en horas por día:

| Actividad | Horas |
|---------------------------------|--------|
| Pruebas exploratorias manuales  | 2 |
| Configuración y ejecución de pruebas automáticas. Monkeys y Rippers | 3 |
| Documentación de evidencias y resultados | 2 |

* Con respecto a la distribución de horas/máquina, cada ingeniero tiene hasta 5 horas diarias por iteración para el uso de las maquinas en pruebas exploratorias manuales.

* Con respecto a la distribución de horas/máquina, las pruebas automáticas podrán usar hasta 5 horas diarias por iteración de la quota total del tiempo disponible.

### Distribución en formato excel.
<img width="1155" alt="Captura de Pantalla 2023-11-03 a la(s) 8 54 25 p m" src="https://github.com/AndersenCastanedaUniAndes/the-software-design-company/assets/142068448/ff546948-9c2e-47c7-94a4-88ee98c82f2b">

### Distribución en formato Gantt o Roadmap.
**Tener en cuenta que la pestaña del tipo de vista en github debe estar en ROADMAP**
https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1

### Distribución en texto 

### Iteración #1
Capacitación personal en pruebas para calidad de software:

- Duración: 3.5 horas
- Plataforma: Udemy

Configuración de herramientas para el agilismo. 

Pruebas exploratorias manuales y unitarias sobre las siguientes funcionalidades:

- Inicio de sesión
- Recuperación de contraseña
- Registrarse
- Ver perfil de usuario
- Editar perfil de usuario

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+1)


### Iteración #2
Pruebas exploratorias manuales y unitarias sobre las siguientes funcionalidades:

- Crear un nuevo miembro
- Editar miembro existente
- Listar y filtrar miembros
- Crear nuevo post
- Editar un post existente
- Modificar un post existente

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+2)

### Iteración #3
Pruebas exploratorias manuales y unitarias sobre las siguientes funcionalidades: 

- Programar publicación de posts
- Modificar posts publicados
- Listar posts
- Filtrar posts
- Crear una nueva página
- Editar una página existente

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+3)

### Iteración #4
Pruebas exploratorias manuales y unitarias sobre las siguientes 	funcionalidades:

- Navegación de página
- Visualizar tablero de métricas
- Explorar contenido
- Crear un nuevo tag
- Editar un post existente
- Personalizar diseño y marca
- Personalizar página de inicio

[Planeación](https://github.com/users/AndersenCastanedaUniAndes/projects/2/views/1?sliceBy%5BcolumnId%5D=62987549&sliceBy%5Bvalue%5D=Iteraci%C3%B3n+4)