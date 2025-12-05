
<img width="1737" height="479" alt="Diagrama de arquitectura" src="https://github.com/user-attachments/assets/6f18308b-f9c6-442f-bd65-a1d1c6d30ba0" />


Arquitectura del Sistema

La arquitectura del sistema está organizada en capas claramente definidas para garantizar mantenibilidad, legibilidad y escalabilidad. El proyecto integra lógica genealógica, representación geográfica y una interfaz gráfica desarrollada con MonoGame.

1. Capa de Presentación (UI / MonoGame)

Esta capa administra toda la interacción con el usuario y la representación visual del sistema. Se basa en MonoGame y utiliza el ciclo de juego (Update / Draw) para manejar eventos y renderizar gráficos.

1.1 Componentes Principales
Game1

Punto de entrada de la aplicación.

Controla el flujo completo del sistema.

Gestiona los modos de operación:

Vista de Mapa Mundial

Vista del Árbol Genealógico

Selección de Ubicación (F1)

Formulario de Nueva Persona (F2)

Renderiza:

Mapa base.

Avatares sobre coordenadas validadas.

Líneas de distancia entre personas.

Árbol genealógico con posiciones jerárquicas.

Panel de información emergente.

Detecta y procesa:

Clics del mouse.

Entradas del teclado.

Orquesta la integración entre UI, árbol genealógico y grafo de residencias.

FormAgregarPersona

Ventana superpuesta utilizada para capturar información de nuevas personas.

Implementación de entrada de texto sin controles UI tradicionales.

Permite seleccionar avatar e ingresar:

Nombre

Cédula

Fechas

Ubicación geográfica

Datos familiares

Expone:

OnGuardar(Persona p)

OnCancelar()

AvatarSelector

Ventana modal para seleccionar avatar.

Muestra 9 avatares disponibles.

Retorna la selección mediante:

OnAvatarSelected(string nombreAvatar)

UIManager

Punto central para futuros componentes de UI.

Coordina overlays y estilos gráficos adicionales.

2. Capa de Servicios (Lógica Central)

Esta capa coordina las operaciones críticas del sistema. Actúa como un intermediario entre el modelo de datos y la UI.

ArbolGenealogicoService

Centraliza y abstrae toda la lógica del árbol genealógico.

Responsabilidades:

Registrar personas con verificaciones estrictas.

Validar coherencia del árbol familiar:

Cédulas únicas.

Fechas válidas.

Ausencia de ciclos familiares.

Restricciones de relaciones.

Consultas:

Ancestros

Descendientes

Hermanos

Búsqueda por cédula

Gestión de relaciones de pareja.

Integración con la UI para actualización del árbol.

Persistencia:

Guarda y carga datos desde arbol_familia.json.

Serializa personas y relaciones genealógicas.

Reconstruye el árbol completo al iniciar el juego.

3. Capa de Dominio (Modelo y Estructuras de Datos)

Contiene las entidades y estructuras fundamentales del sistema. Incluye reglas de negocio puras, independientes de la interfaz gráfica.

3.1 Persona

Modelo principal del sistema.

Contiene:

Datos personales

Nombre

Cédula

Fecha de nacimiento / defunción

Datos geográficos

Latitud / Longitud

Datos visuales

Avatar (Texture2D)

Posición en el mapa o en el árbol

Relaciones familiares

Padre

Madre

Pareja

Hijos

Propiedades derivadas

Edad

Estado de vida (vivo/fallecido)

Funcionalidad:

Validación interna de datos.

Gestión de relaciones familiares.

Determinación de ascendencia/descendencia.

Prevención de incoherencias lógicas.

3.2 Familia

Administra la integridad general del árbol genealógico.

Responsabilidades:

Mantiene un diccionario de personas indexado por cédula.

Controla la consistencia del árbol.

Verifica:

Edad de los padres respecto a los hijos.

Ausencia de lazos cíclicos.

Reglas de parentesco.

Implementa:

Agregar persona.

Obtener ancestros.

Obtener descendientes.

Obtener hermanos.

Validar estructura general.

3.3 GrafoResidencias

Representa la estructura geográfica de residencias entre personas.

Funcionalidad:

Modela un grafo donde cada nodo es una persona.

Gestiona adyacencias y distancias geográficas.

Implementa:

Conexión entre personas.

Distancia usando fórmula de Haversine.

Estadísticas:

Par más cercano.

Par más lejano.

Distancia promedio.

Distancias desde un nodo.

Calcula posiciones para dibujar el árbol genealógico mediante:

AsignarPosicionesJerarquicas()

4. Capa de Utilidades y Cálculos Auxiliares

Contiene funciones complementarias utilizadas desde varias capas.

Incluye:
4.1 Cálculo de Distancias Geográficas

Implementación de Haversine.

Determina distancia exacta entre coordenadas (en km).

4.2 Conversión de Coordenadas

Función ConvertirCoordenadas(lat, lon) en Game1.

Traduce latitud y longitud a una posición dentro del mapa 1280×720.

4.3 Funciones de Renderizado

DrawSmoothLine() — líneas suavizadas.

DrawNameTag() — etiquetas de nombre en nodos del árbol.

4.4 Cálculo de Jerarquías

AsignarPosicionesJerarquicas():

Determina niveles y columnas.

Evita colisiones.

Mantiene coherencia visual del árbol.