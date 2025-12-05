
<img width="1737" height="479" alt="Diagrama de arquitectura" src="https://github.com/user-attachments/assets/11319e7c-8b42-4bd1-bccd-b6fe110b4f79" />


1. Capa de Presentación (UI / MonoGame)

Gestiona toda la interacción con el usuario dentro del motor MonoGame.
Incluye todas las pantallas, formularios y elementos visibles.

Componentes principales:

✔ Game1

Controlador principal de la aplicación.

Maneja el ciclo Update() / Draw().

Renderiza:

El mapa mundial.

Los avatares (fotos) según latitud/longitud.

El árbol genealógico utilizando posiciones pre-calculadas.

Líneas, conexiones y estadísticas visuales.

Detecta clicks del mouse y entrada del teclado.

Maneja los modos:

Vista de mapa

Vista de árbol genealógico

Selección de ubicación (F1)

Formulario de persona (F2)

✔ FormAgregarPersona

Formulario flotante para ingresar datos de una nueva persona.

Captura texto manualmente (sin controles UI).

Selecciona avatar con un botón.

Convierte la entrada en un objeto Persona.

Llama a los callbacks para agregar la persona al grafo y al árbol genealógico.

✔ AvatarSelector

Ventana modal que muestra los 9 avatares disponibles.

Permite seleccionar uno con el mouse.

Devuelve el nombre del avatar mediante OnAvatarSelected.

✔ UIManager

(Actualmente minimalista) encargado de dibujar o actualizar elementos de UI futuros.

✔ ¿Qué se dibuja en esta capa?

Mapa.

Avatares en las coordenadas correctas.

Líneas de distancia entre personas.

Árbol genealógico completo (posiciones jerárquicas).

Panel de información (“i”).

Ventanas superpuestas (formulario, selector).

2. Capa de Servicios / Lógica Principal

Centraliza la lógica que coordina estructuras y reglas del sistema.

✔ ArbolGenealogicoService

Punto de acceso principal al árbol genealógico.

Provee:

Agregar personas validando todos los datos.

Buscar por cédula.

Obtener ancestros, descendientes y hermanos.

Validar la coherencia del árbol.

Se encarga de cargar y guardar datos en JSON a través de clases internas auxiliares.

✔ Responsabilidades reales:

Persistencia del árbol en archivo arbol_familia.json.

Reconstrucción completa del árbol al iniciar el juego.

Validaciones:

Cédula única.

Fechas coherentes.

Relaciones padre/madre lógicas.

Evitar ciclos (evitar que alguien sea su propio ancestro).

Manejo de relaciones de pareja.

👉 Esta capa sirve como “backend” del árbol genealógico.

3. Capa de Datos / Dominio

Define las estructuras internas del proyecto y sus reglas.

Incluye:

✔ Persona (modelo principal)

Contiene:

Datos personales:

Nombre, cédula, fecha de nacimiento, defunción.

Ubicación:

Latitud, longitud.

Datos visuales:

FotoPath, Foto, Position.

Relaciones familiares:

Padre, Madre, Hijos, Pareja.

Propiedades calculadas:

Edad

EstaVivo

Métodos de lógica familiar:

Validación.

Determinar ancestros y descendientes.

Agregar hijos.

✔ Familia

Mantiene el diccionario de personas por cédula.

Controla toda la coherencia:

Padres mayores que hijos.

Evitar incestos ascendentes.

Evitar ciclos.

Permite:

Agregar personas.

Obtener ancestros, descendientes y hermanos.

Obtener total de personas y enumerarlas todas.

✔ GrafoResidencias

Representa la parte geográfica del proyecto.

Incluye:

Diccionario de adyacencias por persona.

Cálculo de distancias (Haversine).

Estadísticas:

Par más cercano.

Par más lejano.

Distancia promedio.

Conversión automática a coordenadas de mapa.

La función clave:

AsignarPosicionesJerarquicas() → genera el árbol para dibujar.

👉 Esta capa es el núcleo matemático y estructural del proyecto.

4. Capa de Utilidades / Cálculos

Aunque no es una carpeta separada, el código incluye varias utilidades:

✔ Cálculo de distancias geográficas

CalcularDistancia(a, b)
Usa la fórmula de Haversine para obtener la distancia en km.

✔ Conversión de latitud/longitud a coordenadas en mapa

ConvertirCoordenadas(lat, lon) en Game1:

Ajusta lat/lon al tamaño del mapa (1280×720).

Proyecta la posición donde se dibuja cada avatar.

✔ Dibujado de líneas suaves

DrawSmoothLine(...)

Crea líneas visualmente limpias con un pequeño glow.

✔ Cálculo de niveles jerárquicos del árbol

CalcularNivelPersona()

Determina en qué “fila” va cada persona del árbol genealógico.

Evita colisiones y mantiene jerarquía.

🎉 Resumen (versión corta)

UI: MonoGame; dibuja mapa, árbol, formularios y estadísticas.

Servicios: ArbolGenealogicoService maneja persistencia, validación y lógica familiar.

Dominio: Persona, Familia y GrafoResidencias contienen las reglas del modelo.

Utilidades: Cálculo de distancias, conversión de coordenadas y dibujo avanzado.
