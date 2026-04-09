# Test práctico: Ciclo de desarrollo de un producto usando Scrum

**Ingenieros encargados de la producción:** Juan David Rincon Cediel y Andres Santiago Ayala Mantilla

## 1. Introducción

Para este caso práctico se desarrolló una solución para la tienda **PixelPets**, la cual necesita una vitrina digital atractiva y funcional para que sus clientes puedan encontrar mascotas de manera rápida y organizada. Actualmente, el problema principal es que mostrar todas las mascotas en una lista desordenada genera confusión y dificulta la búsqueda de la mascota ideal. Según el caso planteado, la aplicación debe permitir buscar por nombre, filtrar por especie o rareza y ordenar por precio, garantizando una experiencia fluida para el usuario.

El desarrollo del producto se abordó usando el marco de trabajo **Scrum**, cubriendo todo el ciclo del proyecto desde la planificación hasta la entrega final, tal como lo exige el enunciado. Además, se asumió que cada hora equivale a un día de trabajo, que el equipo está conformado por dos personas y que todos los artefactos debían ser documentados en el mismo archivo.

## 2. Comprensión del problema a desarrollar

La tienda **PixelPets** ocupa una aplicación funcional que permita visualizar mascotas en término digital con los siguientes parámetros de información:

- ID
- Nombre
- Especie
- Nivel de rareza
- Precio
- Estado de salud

Por otro lado, el sistema debe permitir:

- buscar mascotas por el nombre
- filtrar por tipo de especie
- filtrar por rareza
- ordenar por precio ascendente o descendente
- presentar una buena cadena de información de forma ágil y clara

### Problema identificado

El problema del negocio consiste en que se nos brinda una lista desordenada, la cual afecta una experiencia cómoda para el cliente, ya que se le hace complicado encontrar exactamente lo que busca. Esto reduce que el sistema sea menos eficiente y puede afectar que los clientes tengan intenciones de compra.

### Objetivo del producto

Construir una vitrina digital la cual permita que los clientes de la compañía **PixelPets** puedan encontrar mascotas de manera eficiente, visual y organizada mediante búsqueda, filtros y ordenamiento.

## 3. Justificación de la tecnología elegida

Para este caso práctico se eligió desarrollar el producto por medio de **HTML, CSS y JavaScript** debido a que:

- es una tecnología adecuada para construir una interfaz web rápida y funcional
- permite desarrollar en poco tiempo un prototipo usable
- es ideal para una prueba en clase con tiempo limitado
- facilita implementar búsqueda, filtros y ordenamiento sin depender de herramientas complejas
- el equipo puede demostrar suficiencia técnica en desarrollo frontend de forma clara

También se decidió usar una estructura simple basada en:

- `index.html`
- `style.css`
- `main.js`

Esta decisión se justifica porque el caso no exige autenticación, base de datos ni backend, sino una solución funcional centrada en la visualización y manipulación de datos en pantalla. Desde ingeniería de software, se escogió la solución más simple que satisface el requerimiento, reduciendo complejidad innecesaria.

## 4. Marco de trabajo Scrum aplicado

Elegimos **Scrum** debido a que nos permite organizar el trabajo en iteraciones cortas, priorizar funcionalidades del sistema y mostrar un incremento del trabajo final con el tiempo disponible.

4.1 Roles Scrum

| Rol | Responsable | Justificación |
| ------------  | ------------ | ------------ |
| Product Owner | Santiago Ayala | Define prioridades del producto según las necesidades del cliente |
| Scrum Master | Juan Rincon | Facilita el proceso Scrum y asegura el cumplimiento del flujo de trabajo |
| Developers | Ayala y Rincon | Ambos participan en análisis, diseño, desarrollo, pruebas y entrega |

## 4.2 Justificación de los roles

Se decidió asignar el rol de **Product Owner** a un integrante para centralizar la priorización de funcionalidades y mantener el foco en el valor del producto. El otro integrante asumió el rol de **Scrum Master** para garantizar el seguimiento del proceso, el orden de las tareas y la correcta documentación del sprint. Ambos participaron como **Developers** porque el enunciado indica que, aunque cada estudiante compromete un único caso de uso, ambos deben colaborar en todas las etapas.

## 5. Visión del producto

**Para** los clientes de PixelPets  
**que** desean encontrar su mascota ideal de forma fácil y rápida,  
**la aplicación PixelPets**  
**es** una vitrina digital interactiva  
**que** permite buscar, filtrar y ordenar mascotas  
**a diferencia de** una lista desordenada y difícil de recorrer,  
**nuestro producto** mejora la experiencia de exploración y selección.

## 6. Stakeholders

| Stakeholder | Interés |
| ------------ | ------------ |
| Cliente de PixelPets | Encontrar mascotas fácilmente |
| Dueño de PixelPets | Mostrar mascotas de forma atractiva y funcional |
| Equipo de desarrollo | Entregar un producto usable y cumplir el caso práctico |
| Docente evaluador | Ver aplicación correcta de Scrum, ingeniería de software y desarrollo |

## 7. Requisitos del sistema

### 7.1 Requisitos funcionales

- RF1. El sistema debe mostrar una lista de mascotas con sus datos principales.
- RF2. El sistema debe permitir buscar mascotas por nombre.
- RF3. El sistema debe permitir filtrar mascotas por especie.
- RF4. El sistema debe permitir filtrar mascotas por nivel de rareza.
- RF5. El sistema debe permitir ordenar las mascotas por precio ascendente.
- RF6. El sistema debe permitir ordenar las mascotas por precio descendente.
- RF7. El sistema debe actualizar la visualización de mascotas en función de los filtros y búsquedas aplicadas.

### 7.2 Requisitos no funcionales

- RNF1. La interfaz debe ser clara y fácil de usar.
- RNF2. La respuesta de la búsqueda y filtros debe ser rápida.
- RNF3. La aplicación debe tener una apariencia ordenada y atractiva.
- RNF4. El código debe ser comprensible y mantenible.
- RNF5. El sistema debe funcionar correctamente en un navegador moderno.

### Justificación

Los requisitos funcionales salen directamente de las necesidades planteadas en el caso. Los no funcionales se definieron porque el enunciado resalta que la aplicación debe ser atractiva, funcional y fluida.

## 8. Historias de usuario

### HU1
Como cliente de PixelPets, quiero ver una lista clara de mascotas para explorar las opciones disponibles.

### HU2
Como cliente de PixelPets, quiero buscar una mascota por su nombre para encontrarla rápidamente si ya sé cuál deseo.

### HU3
Como cliente de PixelPets, quiero filtrar las mascotas por especie para ver únicamente las que me interesan.

### HU4
Como cliente de PixelPets, quiero filtrar las mascotas por rareza para encontrar mascotas especiales o coleccionables.

### HU5
Como cliente de PixelPets, quiero ordenar la lista por precio para comparar mascotas baratas o exclusivas.

### HU6
Como cliente de PixelPets, quiero ver el estado de salud de cada mascota para conocer su condición antes de seleccionarla.

## 9. Product Backlog

| ID | Historia de usuario | Prioridad | Valor | Estimación |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| HU1 | Ver lista de mascotas | Alta | 10 | 2 |
| HU2 | Buscar por nombre | Alta | 10 | 2 |
| HU3 | Filtrar por especie | Alta | 9 | 2 |
| HU4 | Filtrar por rareza | Alta | 9 | 2 |
| HU5 | Ordenar por precio | Alta | 9 | 2 |
| HU6 | Ver estado de salud | Media | 7 | 1 |
| HU7 | Mejorar estilos de interfaz | Media | 7 | 2 |
| HU8 | Realizar pruebas del sistema | Alta | 10 | 2 |
| HU9 | Documentar sprint y entrega | Alta | 10 | 3 |

### Justificación del backlog

Se priorizaron primero las funcionalidades que entregan valor directo al usuario: visualización, búsqueda, filtros y ordenamiento. Después se priorizaron pruebas, documentación y mejoras visuales. Esta priorización se hizo siguiendo el principio de entregar primero el valor más importante del producto.

## 10. Planeación del sprint

Dado que el ejercicio debe completarse dentro de la clase y cada hora representa un día de trabajo, se planificó **un solo Sprint corto**, suficiente para construir un incremento funcional.

### Sprint Goal

Desarrollar una vitrina digital funcional para PixelPets que permita visualizar, buscar, filtrar y ordenar mascotas por precio.

### Duración del sprint

1 sprint equivalente al tiempo de clase, modelado como varios días de trabajo según la regla del enunciado.

### Historias comprometidas en el sprint

- HU1
- HU2
- HU3
- HU4
- HU5
- HU6
- HU8
- HU9

### Casos de uso comprometidos por cada estudiante

- **Estudiante 1:** Buscar mascota por nombre
- **Estudiante 2:** Filtrar y ordenar mascotas

### Colaboración conjunta

Aunque cada estudiante se compromete con un caso de uso principal, ambos colaboran en:

- levantamiento de requisitos
- construcción del backlog
- diseño de interfaz
- pruebas
- revisión
- documentación final

Esto cumple la condición del enunciado de trabajo colaborativo en todas las etapas.

## 11. Sprint Backlog

| Historia | Tarea | Responsable | Estado |
| ------------ | ------------ | ------------ | ------------ |
| HU1 | Definir estructura de datos de mascotas | Ambos | Hecho |
| HU1 | Construir vista principal de mascotas | Ambos | Hecho |
| HU2 | Implementar campo de búsqueda por nombre | Estudiante 1 | Hecho |
| HU2 | Programar lógica de búsqueda dinámica | Estudiante 1 | Hecho |
| HU3 | Crear filtro por especie | Estudiante 2 | Hecho |
| HU4 | Crear filtro por rareza | Estudiante 2 | Hecho |
| HU5 | Crear selector de orden por precio | Estudiante 2 | Hecho |
| HU6 | Mostrar salud de cada mascota | Ambos | Hecho |
| HU8 | Realizar pruebas funcionales | Ambos | Hecho |
| HU9 | Documentar proceso Scrum | Ambos | Hecho |

### Justificación

Se dividieron las tareas según el caso de uso principal de cada integrante, pero manteniendo apoyo mutuo. Esto permite aprovechar mejor el tiempo y al mismo tiempo cumplir el trabajo colaborativo.

## 12. Desarrollo diario del sprint

| Día | Actividad principal | Resultado |
| ------------ | ------------ | ------------ |
| Día 1 | Comprensión del problema y definición de requisitos | Requisitos funcionales y no funcionales definidos |
| Día 2 | Construcción del Product Backlog y Sprint Backlog | Historias y tareas priorizadas |
| Día 3 | Diseño básico de la interfaz | Estructura inicial del producto definida |
| Día 4 | Implementación del listado de mascotas | Visualización funcional |
| Día 5 | Implementación de búsqueda por nombre | Búsqueda funcionando |
| Día 6 | Implementación de filtros y ordenamiento | Filtros por especie, rareza y orden por precio funcionando |
| Día 7 | Pruebas, ajustes visuales y documentación | Incremento final listo para entregar |

## 13. Daily Scrum

### Daily 1
Ayer analizamos el problema y levantamos requisitos.  
Hoy construiremos el backlog y definiremos el alcance del sprint.  
No tenemos impedimentos.

### Daily 2
Ayer construimos el backlog y el sprint backlog.  
Hoy diseñaremos la interfaz inicial del sistema.  
No tenemos impedimentos.

### Daily 3
Ayer diseñamos la interfaz.  
Hoy implementaremos la lista base de mascotas y la carga de datos.  
No tenemos impedimentos.

### Daily 4
Ayer implementamos la lista principal.  
Hoy desarrollaremos la búsqueda por nombre.  
No tenemos impedimentos.

### Daily 5
Ayer desarrollamos la búsqueda.  
Hoy implementaremos los filtros por especie y rareza.  
No tenemos impedimentos.

### Daily 6
Ayer implementamos los filtros.  
Hoy programaremos el ordenamiento por precio y haremos pruebas.  
No tenemos impedimentos.

### Daily 7
Ayer finalizamos la funcionalidad principal.  
Hoy haremos revisión final, retrospectiva y preparación de la entrega.  
No tenemos impedimentos.

### Justificación

Se incluyeron Daily Scrum para evidenciar el seguimiento del avance. Aunque se trata de una prueba corta, esto demuestra aplicación formal del marco Scrum.

## 14. Tecnologías usadas
Para el desarrollo de PixelPets se utilizaron tecnologías frontend básicas:

HTML5
Se usó para construir la estructura de la página, incluyendo encabezado, filtros, tarjetas, modal y carrito.

CSS3
Se usó para el diseño visual de la aplicación: colores, tarjetas, animaciones, distribución en cuadrícula, diseño responsive y soporte para modo oscuro y claro.
JavaScript
Se usó para toda la lógica del sistema, incluyendo:

carga de mascotas
renderizado dinámico
búsqueda
filtros
ordenamiento
favoritos
Carrito de compras

## 16. Diseño de la solución

### 16.1 Estructura de datos

Se definió una colección de mascotas en JavaScript con los siguientes campos:

- id
- nombre
- especie
- rareza
- precio
- salud
- emoji
- descripcion

### 16.2 Interfaz de usuario

La interfaz está compuesta por:

- encabezado principal
- sección de estadísticas
- buscador
- filtro por especie
- filtro por rareza
- orden por precio
- botón para limpiar filtros
- tarjetas de mascotas
- botón de favoritos
- botón para ver detalles
- botón para agregar al carrito
- modal de detalle
- carrito lateral
- cambio de tema

### Justificación

Se eligió una interfaz visual, clara e interactiva para organizar mejor el catálogo y facilitar la búsqueda de mascotas.

## 17. Explicación del funcionamiento del producto

La aplicación **PixelPets** carga un conjunto de mascotas y las muestra en tarjetas interactivas. Cada tarjeta presenta nombre, especie, rareza, precio, salud y un avatar visual.

El usuario puede:

- buscar por nombre o especie
- filtrar por especie
- filtrar por rareza
- ordenar por precio
- limpiar filtros
- marcar favoritos
- ver solo favoritos
- abrir un modal con más información
- agregar mascotas al carrito
- eliminar mascotas del carrito
- cambiar entre modo oscuro y claro
- visualizar estadísticas generales

Cada vez que el usuario modifica un control, la aplicación recalcula la lista de mascotas y actualiza la vista. Esto permite una experiencia dinámica y fluida.

Las estadísticas muestran:

- total de mascotas
- cantidad de legendarias
- precio promedio
- especie destacada

El modal permite ver información ampliada de cada mascota, mientras que el carrito permite simular una compra mostrando el total acumulado.

## 18. Pruebas realizadas

| Prueba | Entrada | Resultado esperado | Resultado obtenido |
| ------------ | ------------ | ------------ | ------------ |
| Buscar por nombre | “Drako” | Mostrar solo la mascota Drako | Correcto |
| Buscar por especie | “Robot” | Mostrar mascotas Robot | Correcto |
| Filtrar por especie | “Robot” | Mostrar solo mascotas Robot | Correcto |
| Filtrar por rareza | “Legendario” | Mostrar solo mascotas legendarias | Correcto |
| Orden ascendente | asc | Mostrar primero las de menor precio | Correcto |
| Orden descendente | desc | Mostrar primero las de mayor precio | Correcto |
| Búsqueda sin coincidencias | “XYZ” | Mostrar mensaje de no encontrado | Correcto |
| Combinación de filtros | especie + rareza | Mostrar lista filtrada | Correcto |
| Limpiar filtros | botón “Limpiar filtros” | Restaurar la lista completa | Correcto |
| Agregar a favoritos | clic en “Favorito” | Marcar mascota como favorita | Correcto |
| Ver solo favoritos | botón “Favoritos” | Mostrar solo favoritas | Correcto |
| Quitar de favoritos | clic nuevamente | Eliminar de favoritos | Correcto |
| Ver detalle | clic en “Ver más” | Abrir modal | Correcto |
| Cerrar modal | clic en cerrar o fuera | Cerrar modal | Correcto |
| Agregar al carrito | clic en “Agregar” | Añadir al carrito | Correcto |
| Eliminar del carrito | clic en “Eliminar” | Quitar del carrito | Correcto |
| Compra con carrito vacío | clic en “Comprar ahora” | Mostrar advertencia | Correcto |
| Compra con productos | clic en “Comprar ahora” | Confirmar compra y vaciar carrito | Correcto |
| Cambio de tema | clic en botón de tema | Alternar tema | Correcto |
| Estadísticas | cargar aplicación | Mostrar datos generales | Correcto |

### Justificación

Las pruebas se realizaron sobre las funciones principales y complementarias del sistema para verificar que el producto responde correctamente a las acciones del usuario.

## 19. Incremento del producto

Al finalizar el sprint se obtuvo un incremento funcional que incluye:

- listado de mascotas en tarjetas
- búsqueda por nombre o especie
- filtro por especie
- filtro por rareza
- ordenamiento por precio
- visualización del estado de salud
- estadísticas generales
- botón para limpiar filtros
- favoritos
- visualización de favoritos
- modal con detalle de mascota
- carrito de compras
- total acumulado en el carrito
- cambio entre modo oscuro y modo claro

### Justificación

El incremento cumple con los requisitos del caso y añade mejoras que hacen la aplicación más interactiva y atractiva.

## 20. Sprint Review

Durante la revisión del sprint se validó que el producto responde al problema principal de PixelPets, permitiendo encontrar mascotas de forma más organizada, clara y dinámica.

### Funcionalidades demostradas

- visualización de mascotas
- búsqueda por nombre o especie
- filtro por especie
- filtro por rareza
- ordenamiento por precio
- limpieza de filtros
- estadísticas
- favoritos
- modal con detalles
- carrito
- cambio de tema

### Resultado de la review

El sprint se considera exitoso porque se entregó un producto funcional y demostrable que satisface los requerimientos principales del caso.

## 21. Sprint Retrospective

### Qué salió bien

- Se entendió rápidamente el problema.
- La priorización inicial fue adecuada.
- Se construyó primero la funcionalidad base y luego se añadieron mejoras.
- La interfaz final resultó más atractiva y dinámica.
- Las pruebas confirmaron el correcto funcionamiento del sistema.

### Qué salió mal

- El tiempo fue limitado para integrar persistencia de datos.
- Algunas decisiones visuales se ajustaron al final.
- No se implementaron imágenes reales de mascotas.

### Qué se puede mejorar

- Incorporar persistencia con localStorage o base de datos.
- Agregar imágenes reales.
- Añadir más filtros.
- Mejorar aún más el diseño responsive.

### Justificación

La retrospectiva permitió identificar fortalezas, dificultades y oportunidades de mejora, evidenciando aprendizaje continuo durante el sprint.

## 22. Justificación desde ingeniería de software

### 22.1 Enfoque incremental

Se construyó primero la base del sistema y luego se añadieron nuevas funcionalidades, permitiendo entregar valor desde etapas tempranas.

### 22.2 Priorización por valor

Se priorizaron búsqueda, filtros y ordenamiento porque responden directamente al problema del usuario.

### 22.3 Simplicidad de la solución

Se eligió una solución con HTML, CSS y JavaScript, adecuada al alcance del caso y sin complejidad innecesaria.

### 22.4 Usabilidad

La interfaz fue diseñada para mejorar la navegación, organizar mejor la información y facilitar la interacción del usuario.

### 22.5 Calidad del producto

Se realizaron pruebas funcionales sobre las características críticas del sistema para asegurar su correcto comportamiento.

## 23. Justificación apoyada en estadística

La búsqueda, el filtrado y el ordenamiento reducen el número de opciones visibles y facilitan la toma de decisiones del usuario.

Por ejemplo, si el catálogo muestra 18 mascotas y un filtro reduce la lista a 3 o 4, el usuario analiza solo una parte del total. Esto disminuye la carga de búsqueda y mejora la eficiencia del sistema.

Además, el ordenamiento por precio facilita la comparación entre opciones, y las estadísticas generales permiten comprender rápidamente el catálogo disponible.

## 24. Entrega final

Se entrega una aplicación web funcional desarrollada con HTML, CSS y JavaScript que incluye:

- daily scrum
- tecnologías usadas
- estructura del proyecto
- diseño de la solución
- explicación del funcionamiento
- pruebas funcionales
- incremento del producto
- sprint review
- sprint retrospective
- justificaciones técnicas y metodológicas

- ## 25. Conclusiones

El desarrollo de PixelPets permitió aplicar Scrum en un caso académico y construir un producto funcional que responde a la necesidad principal del cliente: encontrar mascotas de manera organizada, rápida y clara.

La solución cumple con los requisitos base e incorpora mejoras como favoritos, carrito, modal, estadísticas y cambio de tema, lo que aumenta el valor del producto final.

El trabajo demuestra planificación, desarrollo incremental, validación mediante pruebas y aplicación de principios de ingeniería de software como simplicidad, usabilidad y mejora continua.
