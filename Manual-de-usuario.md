Manual de Usuario

A continuación se describe el funcionamiento general de la aplicación y las acciones que el usuario puede realizar dentro del sistema.

1. Inicio de la Aplicación

Al ejecutar el programa (requiere tener instalada la extensión de MonoGame), se muestra la ventana principal, la cual contiene un mapa mundial interactivo.
En este mapa aparecerán las ubicaciones de los familiares registrados.

En la esquina superior izquierda se encuentra el ícono “Información”, el cual despliega una lista de instrucciones esenciales para operar la aplicación.

Controles principales

“;” : Mostrar u ocultar el árbol genealógico.

“F1” : Seleccionar una ubicación en el mapa utilizando el mouse.

“/” : Mostrar u ocultar el formulario de registro.

ESC : Salir de la aplicación.

Mouse : Al hacer clic sobre una persona en el mapa se muestran distancias y estadísticas asociadas.

<img width="1410" height="740" alt="image" src="https://github.com/user-attachments/assets/3a34fc12-2c16-48fb-bb88-1e19bbdda846" />
<img width="1408" height="739" alt="image" src="https://github.com/user-attachments/assets/7e91bd41-a88d-43fb-af9a-a581c1d2a28f" />


2. Formulario de Registro

El sistema incluye un formulario destinado a ingresar nuevos miembros del árbol genealógico.
La navegación entre los diferentes campos se realiza mediante la tecla TAB.

2.1 Ingreso de información

El formulario permite registrar los siguientes datos:

Nombre completo.

Número de cédula.

Fecha de nacimiento.

Coordenadas geográficas (latitud y longitud).

Fotografía o avatar asociado.

Relaciones familiares (madre, padre y pareja).

Una vez completados los campos, el usuario debe presionar ENTER para agregar la persona al sistema.

2.2 Restricciones y validaciones

La fecha de nacimiento debe registrarse en formato M/D/Y, sin ceros a la izquierda (por ejemplo: 1/5/2000 y no 01/05/2000).

Para que las relaciones familiares se generen correctamente, los padres deben registrarse antes que los hijos. De lo contrario, no será posible establecer la conexión correspondiente.

El avatar puede seleccionarse mediante el apartado “Elegir Avatar” incluido en la parte inferior del formulario.

Al confirmar con ENTER, la persona registrada aparecerá en el panel lateral derecho del formulario.

<img width="1403" height="731" alt="image" src="https://github.com/user-attachments/assets/ec84d55d-bba1-4bbe-b7de-b1a2f498283b" />
<img width="1407" height="737" alt="image" src="https://github.com/user-attachments/assets/7e032194-5ecb-4a77-96e7-2bb8cb753a28" />
<img width="1408" height="739" alt="image" src="https://github.com/user-attachments/assets/d3912f66-3703-4ff1-aadc-cd6f9e4f5096" />
<img width="1408" height="740" alt="image" src="https://github.com/user-attachments/assets/8a11565b-0c5b-402f-a7b8-cd919552448e" />
<img width="1407" height="737" alt="image" src="https://github.com/user-attachments/assets/a2b5f896-6e52-4886-95a3-3433aba277ca" />



3. Visualización en el Mapa

El mapa mundial constituye la vista principal de la aplicación.
Para acceder rápidamente a él, se utiliza nuevamente la tecla “;”, que muestra u oculta esta vista según sea necesario.

En el mapa se representan todas las personas registradas mediante su fotografía o avatar, posicionadas de acuerdo con sus coordenadas geográficas.

3.1 Interacciones disponibles

Al desplazar el mouse sobre una persona y realizar clic, el sistema muestra:

Las distancias entre dicha persona y el resto de los familiares.

Elementos visuales que representan esta información dentro del mapa.

Las estadísticas generadas, que incluyen:

Par de familiares más lejano

Par de familiares más cercano

Promedio de distancias entre familiares

Esta funcionalidad permite analizar de manera sencilla la dispersión geográfica de toda la familia.
<img width="1406" height="736" alt="image" src="https://github.com/user-attachments/assets/cceb9af8-9759-480b-8e89-38351548e9ed" />
<img width="1403" height="731" alt="image" src="https://github.com/user-attachments/assets/4b970626-3d19-451d-9e21-b606f8b67023" />
<img width="1409" height="736" alt="image" src="https://github.com/user-attachments/assets/66b2b32c-9a15-4c47-abf7-a1b655f4323f" />

4. Finalización

En cualquier momento, el usuario puede finalizar la ejecución del sistema presionando la tecla ESC.
La aplicación se cerrará de forma inmediata y segura.
