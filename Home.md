# CubeX - Documentación del proyecto
<img align="right" style="margin-left:10px;" height="240" alt="bannerCubeX" src="https://github.com/user-attachments/assets/e38d8822-ce27-4d26-ade0-925d830965b7" />

Bienvenido a la Wiki oficial de **CubeX**, una aplicación desarrollada para ayudar a speedcubers en todos los niveles en su progreso, desde sus primeras resoluciones hasta la optimización avanzada de métodos como CFOP reducido, avanzado o diferentes cubos.
Esta documentación reúne toda la información técnica y funcional del proyecto, así como detalles del proceso de diseño, planificación y las futuras ampliaciones previstas.

Puedes usar esta Wiki como guía de referencia tanto si quieres comprender la arquitectura interna del proyecto, colaborar o simplemente conocer mejor la aplicación.

<BR>

## Objetivo general de la aplicación
**CubeX** nace con la intención de ofrecer un espacio completo para que cualquier speedcuber pueda registrar, analizar y mejorar sus tiempos de resolución.
La aplicación combina herramientas de entrenamiento, estadísticas avanzadas y opciones de personalización que permiten adaptar la experiencia a todo tipo de usuarios.

El objetivo principal es proporcionar una plataforma fiable, accesible y visualmente clara que integre en un mismo lugar:
- un cronómetro para las resoluciones.
- scrambles para múltiples cubos con opcion de personalizarlo.
- análisis de estadisticas detallado.
- exportación de tiempos de resolucion.
- un entorno visual flexible, accesible y multilingüe.

Todo ello se complementa con elementos de diseño y usabilidad pensados para mejorar la experiencia de entrenamiento diario, tanto para usuarios principiantes como avanzados.

<table width="100%">
  <tr>
    <td width="33%"> <img width="150" src="https://github.com/user-attachments/assets/6c4bac04-908e-4f91-a41c-b62deeab2bb3"/>  </td>
    <td width="33%"> <img width="150" src="https://github.com/user-attachments/assets/9a31ea3e-ce08-4909-96dc-9e591fd024da"/> </td>
    <td width="33%"> <img width="150" src="https://github.com/user-attachments/assets/cb4dc250-6fba-43c9-8841-d1500659d970"/> </td>
  </tr>
</table>

## Funcionalidades principales
La aplicación incluye una serie de características diseñadas para cubrir las necesidades habituales en el entrenamiento de speedcubing:

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Gestión y análisis de tiempos**
   - Añadir, editar o eliminar tiempos.
   - Aplicar penalizaciones personalizadas (+2, DNF, sin penalización).
   - Búsqueda filtrada por comentarios o por tiempo.

<img align="right" style="margin-left:10px;" height="440" alt="statisticsScreen" src="https://github.com/user-attachments/assets/d80cc44d-4bf3-47f1-81bc-b1f6279fd4ce"/>

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Scrambles**
   - Generación de scrambles adaptados al tipo de cubo seleccionado (3×3, Skewb, Megaminx, etc.).
   - Añadir scrambles personalizados.

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Sesiones y tipos de cubo**
   - Creación y administración de sesiones y tipos de cubos.

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Estadísticas visuales**
   - Cálculo de PB, medias y gráficas.
   - Información detallada por sesión y por tipo de cubo.

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Exportación y compartir**
   - Exportación en PDF de los tiempos de una sesión.
   - Opción para compartir los tiempos directamente desde la aplicación.

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Gestión de usuarios**
   - Registro y acceso con verificación por correo electrónico.
   - Perfil personalizable: nombre, avatar, preferencias de idioma, etc.

#### <img width="20" src="https://github.com/estelaV9/TFG_CubeX/blob/master/assets/app_logo.png"/> **Opciones avanzadas**
   - Sonidos y vibraciones configurables.
   - Temporizador con inspección.
   - Diferentes notificaciones.

## Tecnologías
El proyecto integra varias herramientas y servicios:
- **<img src="https://github.com/estelaV9/estelaV9/blob/main/Image/imagesProgrammingLanguages/flutter_logo.png" alt="LogoFlutter" width="15"/> Flutter y <img src="https://github.com/estelaV9/estelaV9/blob/main/Image/imagesProgrammingLanguages/dart_logo.png" alt="LogoDart" width="15"/> dart** - plataforma principal para el desarrollo multiplataforma (Android, iOS, Windows, macOS y Linux).
- **<img src="https://github.com/estelaV9/estelaV9/blob/main/Image/imagesProgrammingLanguages/supabase_logo.png" alt="LogoSupabase" width="15"/> Supabase** - backend externo encargado de la base de datos, autenticación y almacenamiento de archivos.
- **<img src="https://github.com/estelaV9/estelaV9/blob/main/Image/imagesProgrammingLanguages/figma_logo.png" width="15"/> Figma** - herramienta de diseño y prototipado para la interfaz de usuario.
- **<img alt="LogoGit" width="15" src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Git_icon.svg/2048px-Git_icon.svg.png"/> Git y <img alt="LogoGit" width="15" src="https://cdn.freebiesupply.com/logos/large/2x/github-icon-1-logo-black-and-white.png"/> GitHub** - control de versiones, issues, pull requests y gestión del backlog mediante GitHub Projects.
- **<img alt="LogoIntelliJ" width="15" src="https://img.icons8.com/?size=256&id=F7REdHlg6KJX&format=png"> IntelliJ IDEA** - entorno de desarrollo principal.


## Estado actual del proyecto
El desarrollo de **CubeX** continúa activo y actualmente se está trabajando en una de las ampliaciones más importantes hasta el momento:

### Sistema de aprendizaje guiado (“Learn Guide”)
Esta nueva funcionalidad permitirá al usuario elegir un tipo de cubo desde un carrusel y seleccionar uno de los métodos disponibles para visualizar un tutorial completo dividido en pasos.
Dentro de cada paso se incluirá:
- una explicación detallada.
- imágenes.
- navegación paso a paso.
- mensaje final cuando ha termiando el tutorial.

En métodos como Fridrich (CFOP), durante las fases de OLL y PLL, se mostrará cada caso con:
- su representación visual.
- el algoritmo correspondiente.
- y accesos a la siguiente tarjeta/caso.

### Estado de implementación
Esta funcionalidad se desarrolla actualmente en varias ramas dentro del repositorio. La rama principal de la feature es:
`feature/learn-guide/ui`

Y sobre ella se han ido creando subramas para:
- **UI del carrusel de tipos de cubo**: diseño y comportamiento del selector.
- **Pantallas principales del módulo**: estructura, navegación y organización general.
- **Sistema de pasos del método (`stepper`)**: implementar la interacción para seguir cada paso del tutorial.
- **Integración de `SliverAppBar`**: implementación del carrusel dentro del scroll principal.
- **Modelado de datos de cubos y métodos**: definición de clases y estructuras asociadas.
- **Contenedores de los métodos**: diseño y presentación del listado.
- **Gestión de datos desde Supabase**: obtención de métodos, pasos y su contenido desde la base de datos.
- **Redacción del contenido y plantillas visuales**: redacción del contenido del paso y creación de tarjetas para cada paso.

<br>

---
>_Estela de Vega Martín | CubeX_