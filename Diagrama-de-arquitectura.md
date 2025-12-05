
<img width="1737" height="479" alt="Diagrama de arquitectura" src="https://github.com/user-attachments/assets/11319e7c-8b42-4bd1-bccd-b6fe110b4f79" />


Arquitectura del Sistema

La arquitectura del sistema está estructurada en capas claramente definidas, con responsabilidades separadas para facilitar la mantenibilidad, escalabilidad y comprensión del proyecto. El sistema combina renderización en tiempo real mediante MonoGame, gestión de datos genealógicos, representación geográfica y persistencia en disco.

1. Capa de Presentación (UI / MonoGame)

Esta capa gestiona toda la interacción visual y de entrada del usuario. Está construida sobre MonoGame, utilizando un loop de juego tradicional (Update / Draw).

Componentes principales
Game1

Punto de entrada y controlador central del sistema.

Administra los modos de interacción:

Vista del mapa mundial.

Vista del árbol genealógico.

Selección de ubicación geográfica.

Formulario de registro de personas.

Procesa eventos del mouse y teclado.

Renderiza:

El mapa base.

Avatares en sus respectivas coordenadas.

Líneas de distancia entre personas.

Panel de información (“i”).

Árbol genealógico jerárquico.

Coordina la integración entre UI, grafo de residencias y árbol genealógico.

FormAgregarPersona

Interfaz superpuesta para registrar nuevas personas.

Implementa captura manual de texto (sin componentes UI tradicionales).

Permite seleccionar avatar, validar campos y crear una instancia de Persona.

Expone el callback OnGuardar para comunicar la creación hacia las capas inferiores.

AvatarSelector

Ventana modal de selección de avatar.

Muestra los 9 avatares disponibles y retorna la elección mediante OnAvatarSelected.

UIManager

Encargado de manejar elementos de UI adicionales y proveer un punto de expansión futura.

2. Capa de Servicios (Lógica Central)

Actúa como intermediario entre la capa de presentación y las estructuras de dominio. En esta capa se concentran las reglas del negocio, la persistencia y la validación del árbol genealógico.

ArbolGenealogicoService

Encapsula la lógica del árbol genealógico.

Gestiona:

Registro de personas con validaciones estrictas.

Búsquedas por cédula.

Obtención de ancestros, descendientes y hermanos.

Establecimiento de relaciones de pareja.

Validación de consistencia del árbol.

Implementa persistencia en JSON mediante:

Serialización de personas y sus relaciones.

Reconstrucción completa del árbol al iniciar la aplicación.

Provee métricas de integridad y soporte para pruebas.

3. Capa de Dominio (Modelo y Estructuras de Datos)

Contiene las entidades fundamentales del sistema y sus reglas internas. Esta capa no depende de MonoGame, excepto por atributos visuales que utiliza la UI.

Persona

Modelo principal con:

Información personal (nombre, cédula, nacimiento, defunción).

Información geográfica (latitud/longitud).

Información visual (avatar, posición en el árbol).

Relaciones familiares:

Padre, Madre, Pareja, Hijos.

Propiedades derivadas:

Edad

EstaVivo

Métodos de lógica genealógica:

Validación de datos.

Determinación de ascendencia y descendencia.

Mantenimiento de coherencia en relaciones de parentesco.

Familia

Estructura de apoyo que mantiene la integridad del árbol:

Diccionario de personas por cédula.

Reglas de coherencia:

Padres mayores que los hijos.

No permitir ciclos familiares.

Restricciones de pareja según ascendencia.

Métodos principales:

Agregar persona.

Consultar ancestros, descendientes y hermanos.

Validar consistencia general.

GrafoResidencias

Estructura complementaria que gestiona la información geográfica:

Diccionario de adyacencias entre personas.

Utiliza la fórmula de Haversine para distancias reales.

Funciones de análisis:

Par más cercano.

Par más lejano.

Distancia promedio.

Distancias relativas desde un nodo.

Algoritmo propio para Asignación de posiciones jerárquicas, usado para dibujar el árbol.

4. Capa de Utilidades y Cálculos Auxiliares

Conjunto de funciones transversales utilizadas por varias capas del sistema.

Incluye:

Cálculo de distancias geográficas

Implementado en GrafoResidencias.CalcularDistancia.

Basado en la fórmula de Haversine para distancias entre coordenadas.

Conversión de coordenadas a espacio 2D

Función ConvertirCoordenadas en Game1.

Transformación lat/lon → posición en mapa 1280×720.

Dibujo avanzado

DrawSmoothLine: líneas suavizadas para visualizar conexiones.

DrawNameTag: etiqueta de nombres en nodos del árbol genealógico.

Cálculo jerárquico

AsignarPosicionesJerarquicas determina niveles y columnas para el árbol visual.

Resumen General

El sistema combina tres pilares principales:

Visualización interactiva mediante MonoGame.

Modelo genealógico robusto con validaciones estrictas y persistencia en JSON.

Análisis geográfico mediante un grafo para cálculos de distancia y distribución visual.

El diseño en capas permite una separación clara entre la UI, la lógica de negocio, las estructuras de datos y las utilidades, garantizando orden y extensibilidad para futuras mejoras.