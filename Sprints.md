# Sprints
## Sprint 0

Requerimientos
En GitHub dentro de PROJECT Crear/Actualizar la descripción y el tablero Kanban con el product Backlog - TO-DO In progress y Done.
Tener en sección ISSUES dar de alta todas las Historias de Usuarios (US) con nomenclatura #US01 #TK01 y asignarlas a un SPRINT (Milestones).
Crear la landing Page y subirla al repo grupal, con GIT , en una rama por desarrollador para que cada uno tenga una copia.
Pueden activar en GitHub la opción discussion para reflejar avances individuales.
Sprint review
Definimos la estructura del proyecto de Github, la lista de User Stories y sus definiciones, definimos el diseño de la landing page y desarrollamos la misma. Trabajamos en ramas y nos organizamos correctamente para evitar conflictos al estar trabajando principalmente en un único archivo. Realizamos eventos virtuales 2 veces por semana para realizar todas las tareas y, debido a esto, no vimos la necesidad de activar las discussions en Github.

## Sprint 1

Requerimientos
Maquetado de frontend con los módulos para las secciones

Página de inicio
Registro de usuario
Login de usuario
Tablero de control o Dashboard
Sprint review
Migramos el desarrollo estático de la landing page a un proyecto de Angular, además de crear el sistema de routing de la aplicación y crear las demás páginas planificadas para este sprint. Mantuvimos la metodología de los eventos virtuales 2 veces por semana, pero empezamos a notar un decrecimiento en la asistencia y en la cantidad de participantes activos, lo cual a su vez implicó que no pudimos llegar a completar todo el sprint en la fecha planificada, sino una semana después.

## Sprint 2

Requerimientos
Requerimientos Incremento al producto, definición del backend

Registro de usuario
Login de usuario
Tablero de control o Dashboard con módulos planteados
Los formularios deberán tener estilos semánticos que provee Bootstrap y validaciones en TypeScript. Ejemplo: campos requeridos, formato de datos (mail, longitud cadena, numérico). Emplear los input type adecuados en cada campo. NOTA: la entrega se realiza en el repo grupal en la rama main.
Sprint review
Realizamos las validaciones de los formularios de login, registro y de contacto, además de definir la base de datos que usaremos a lo largo del proyecto. Nos resultó complejo realizar la definición del Diagrama de Entidad Relación, pero finalmente llegamos a un modelo que nos pareció correcto. Durante este sprint resultó más complicado mantener la metodología de los eventos virtuales 2 veces por semana, pero eso no impidió llegar a tiempo con el sprint, pudiendo terminarlo en tiempo y forma.

## Sprint 3

Requerimientos
Incremento al producto (front + back integrado)

Validaciones con Angular
Tablero de control (Dashboard) funcional
Token (opcional)
Sprint review
En este Sprint completamos la vinculación entre el Frontend y el Backend, haciendo funcional el registro de usuarios. Se realizaron las correcciones necesarias para el correcto funcionamiento del módulo de compra/venta/transferencia y su conexión con el servidor. Se estableció la creación de un token que permite validar que los usuarios han realizado un login exitoso, y se agregaron los Guards para proteger las rutas del Dashboard para que solo los usuarios logueados puedan verla. Se personalizaron los mensajes de respuesta del Backend en el controlador de registro de usuarios para mostrar un mensaje de error según el caso que se trate. Se corrigió el listado de últimos movimientos para mostrar información adecuada a cada columna, en vez de solo mostrar el dato puro almacenado en la base de datos. Se agregó una clase configApp que permite cambiar las direcciones para que solamente cambiando allí pueda utilizarse en producción o en desarrollo. Se agregó un mensaje de mensaje enviado cuando se completa y envía el formulario de contacto. Durante el transcurso del Sprint perdimos otro integrante del equipo, lo que trajo complicaciones tanto de redistribución de tareas como de organización del tiempo para completar todos los requerimientos del mismo.