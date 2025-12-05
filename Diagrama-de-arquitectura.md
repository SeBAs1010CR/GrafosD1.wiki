
<img width="1737" height="479" alt="Diagrama de arquitectura" src="https://github.com/user-attachments/assets/6f18308b-f9c6-442f-bd65-a1d1c6d30ba0" />


# Arquitectura del Sistema

La arquitectura del proyecto se divide en capas con responsabilidades bien definidas.  
El sistema combina lógica genealógica, representación geográfica y una interfaz visual construida con MonoGame.

# 1. Capa de Presentación (UI / MonoGame)

Encargada de toda la interacción visual del usuario.

## 1.1 Componentes principales

### Game1
- Punto de entrada de la aplicación.
- Controla el ciclo del juego.
- Gestiona los modos:
  - Vista del mapa mundial.
  - Vista del árbol genealógico.
  - Selección de ubicación (F1).
  - Formulario de nueva persona (F2).
- Renderiza:
  - Mapa mundial.
  - Avatares en el mapa.
  - Líneas de distancia.
  - Panel de información.
  - Árbol genealógico.
- Procesa entradas:
  - Teclado.
  - Mouse.
- Coordina:
  - Árbol genealógico.
  - Grafo de residencias.
  - Formularios.
  - Selectores.

### FormAgregarPersona
- Ventana superpuesta para registrar nuevas personas.
- Permite ingresar:
  - Nombre.
  - Cédula.
  - Fecha de nacimiento.
  - Fecha de defunción.
  - Ubicación (latitud/longitud).
  - Datos de padre y madre.
  - Pareja.
- Selección de avatar mediante un botón.
- Callback:
  - `OnGuardar(Persona)`.

### AvatarSelector
- Ventana modal con la lista de 9 avatares disponibles.
- Callback:
  - `OnAvatarSelected`.

### UIManager
- Gestor general de elementos visuales.
- Coordina capas de UI y superposiciones.

---

# 2. Capa de Servicios (Lógica Central)

Intermedia entre UI y modelos principales.

### ArbolGenealogicoService
- Controla la integridad del árbol genealógico.
- Registra nuevas personas validadas.
- Evita ciclos familiares.
- Proporciona:
  - Ancestros.
  - Descendientes.
  - Hermanos.
  - Búsqueda por cédula.
- Mantiene persistencia en JSON:
  - Guarda automáticamente.
  - Reconstruye el árbol al iniciar.

---

# 3. Capa de Dominio (Modelos y Estructuras)

Modelos centrales del proyecto.

### Persona
- Nombre.
- Cédula.
- Fecha de nacimiento.
- Fecha de defunción.
- Latitud.
- Longitud.
- Avatar.
- FotoPath.
- Posición en mapa.
- Posición en árbol genealógico.
- Relaciones:
  - Padre.
  - Madre.
  - Pareja.
  - Hijos.
- Propiedades calculadas:
  - Edad.
  - Estado (vivo/fallecido).
- Métodos:
  - Validación.
  - Determinar ascendencia/descendencia.

### Familia
- Diccionario interno por cédula.
- Valida coherencia:
  - Fechas.
  - Padres mayores que hijos.
  - Sin ciclos.
- Métodos:
  - Agregar persona.
  - Buscar por cédula.
  - Obtener ancestros.
  - Obtener descendientes.
  - Establecer parejas.

### GrafoResidencias
- Cada persona es un nodo del grafo.
- Adyacencias representan distancias geográficas.
- Calcula:
  - Distancias desde un nodo.
  - Par más cercano.
  - Par más lejano.
  - Promedio de distancias.
- Usa fórmula de Haversine.
- Contiene:
  - `AsignarPosicionesJerarquicas()` para render del árbol.

---

# 4. Capa de Utilidades

Funciones auxiliares que mejoran la experiencia gráfica y los cálculos.

### Distancias geográficas
- Implementación de Haversine para kilómetros.

### Conversión de coordenadas
- `ConvertirCoordenadas(lat, lon)` en Game1.
- Ajusta al mapa 1280×720.

### Renderizado
- `DrawSmoothLine()` para líneas suavizadas.
- `DrawNameTag()` para etiquetas.

---

# Resumen General

El sistema integra:
- UI en MonoGame.
- Modelo genealógico robusto.
- Grafo geográfico.
- Servicios de validación y persistencia.
- Arquitectura modular y escalable.

